This page describes the `$cache-control` operation and the terminology client caching protocol it supports. It is intended for implementers of terminology clients and terminology servers.

### The problem

A terminology client (such as a validator or an IG publisher) typically validates or expands many resources against the same set of value sets and code systems. Where those value sets and code systems are not already known to the server &mdash; for example, the ones being defined in the implementation guide that is currently being built &mdash; the client has to send them to the server. Sending the full definitions on every `$validate-code` or `$expand` call is wasteful: the same large resources are serialized and transmitted over and over.

The caching protocol lets a client send each value set or code system to the server **once**, and then refer to it by url on subsequent calls. The server holds the registered resources in a cache, keyed by a **cache-id**.

### How it works

The protocol is explicit and server-driven:

1. **Start.** The client calls `$cache-control` with `mode=start`. The server creates a cache and returns its identifier in the `cache-id` output parameter. The client may front-load resources into the cache in this call (as `tx-resource` parameters), and may set the [`sealed`](#sealed-and-unsealed-caches) parameter to control whether the cache is fixed at creation or is allowed to grow.

2. **Use.** On subsequent `$validate-code` and `$expand` requests, the client sends the cache-id as the **`X-Cache-Id` HTTP header**. The server makes the resources registered under that cache-id available to the operation. In an [unsealed cache](#sealed-and-unsealed-caches), resources are populated by sending them &mdash; as `tx-resource`, or as the primary `valueSet`/`codeSystem` being validated/expanded &mdash; the first time they are needed; thereafter the client refers to them by `url` (and `valueSetVersion`/`version`) alone, and the server resolves them from the cache. In a sealed cache (the default), the cache holds only what was front-loaded at `start`, and does not grow.

3. **End.** When the client is finished (for example, at the end of a build), it calls `$cache-control` with `mode=end`, sending the cache-id in the `X-Cache-Id` header. The server releases the cache. If the client does not call `end` (for example, because it crashed), the server releases the cache on an idle timeout instead.

A fourth mode, [`check`](#keeping-a-cache-alive), lets a client ask whether its cache is still there &mdash; and keeps it there. A fifth, [`list`](#asking-what-a-cache-holds), lets a client ask what its cache holds.

The cache-id is carried as an HTTP header, rather than as an operation parameter, so that it is transport metadata rather than terminological content: it can be acted on by proxies and load balancers, and read by the server before the request body is parsed. For the same reason, the server reports whether a request added resources to the cache in a response header, [`X-Cache-Added`](#knowing-what-a-request-added).

### Why the server issues the cache-id

It is essential that the **server** allocates the cache-id (at `mode=start`), not the client. Because the server owns the identifier, it always knows which cache-ids are live. This lets it distinguish two situations that are otherwise indistinguishable:

* a request that refers to a cache-id the server has (resolve the registered resources), versus
* a request that refers to a cache-id the server does **not** have &mdash; one that was never created, or has expired, or has already been released.

The second case is reported as an error. The request fails with HTTP status **`404 Not Found`**, and the returned `OperationOutcome` has an issue whose `details.coding` carries the code [`cache-id-unknown`](CodeSystem-tx-issue-type.html) from `http://hl7.org/fhir/tools/CodeSystem/tx-issue-type`. `404` is the appropriate status because the cache the request named is, as far as the server is concerned, simply not there. The coded issue is deliberately a **distinct, coded** signal, and it &mdash; not the status code alone &mdash; is what a client should key on: it means something different from a value set or code system genuinely not being found. A client that sees `cache-id-unknown` knows its cache is gone (and could, if it chose, start a new cache and replay its registrations), whereas an unknown value set is an authoring problem. Without this distinction, a lost cache masquerades as a content error, and implementers waste time hunting for an authoring mistake that does not exist.

### Capability negotiation

A server advertises support for this protocol by declaring the `$cache-control` operation at the system level in its `CapabilityStatement`. A client uses the protocol only against servers that advertise it; against any other server it simply inlines the resources on every request (correct, just not optimised). The operation declares `affectsState = true`; conformant clients invoke `start` and `end` with `POST`.

### Keeping a cache alive

A server will not hold a cache forever. A client that stops using a cache &mdash; because it finished, or crashed, or simply moved on &mdash; leaves the server holding resources nobody will ask for again, so servers release a cache that has gone unused for some period. This is what makes `mode=end` an optimisation rather than an obligation.

The complication is that **a client can still depend on a cache it has not used recently**. Terminology clients cache aggressively themselves: a validator or IG publisher that has already resolved a code answers from its own local cache and never reaches the server at all. A client can therefore be working hard, and still relying on its server-side cache, while sending the server nothing for a long time. The usual shape of the resulting failure is that a build runs for a long stretch served entirely from local caches, and then the first code that *does* need the server &mdash; typically something rare, which is exactly why it was not cached locally &mdash; fails, because the cache the client was counting on timed out somewhere in the quiet period.

`mode=check` addresses this. The client sends the cache-id in the `X-Cache-Id` header, and the server reports whether that cache is still valid:

* If it is, the response has `valid = true`, along with `sealed`, the number of resources the cache holds (`resource-count`), how long it had been idle in seconds (`idle`), and &mdash; where the server is willing to say &mdash; the idle timeout it applies, in seconds (`timeout`). A client should use `timeout` to size its checking interval to the server it is actually talking to, rather than guessing; checking at some fraction of the timeout (a third, say) leaves room for a missed check.

* If it is not, the response has `valid = false` and an `outcome` parameter containing an `OperationOutcome` with the `cache-id-unknown` issue described above &mdash; the same coded issue that a request using the cache-id would have failed with.

**A check counts as use.** If the cache is valid, checking it resets its idle timer. This is deliberate: a client that asks whether its cache is still there is, by definition, a client that still wants it, and there is no useful case for asking the question while wanting the answer to become "no". So a client that expects to go quiet does not need any other mechanism to keep its cache alive &mdash; it just checks. (Note that the `idle` value reported is the idle time as it was *before* the check reset it, so a client can see how close it came.)

A check for a cache the server does not have is **not** an error: it returns HTTP `200` with `valid = false`, unlike a `$validate-code` or `$expand` request carrying the same cache-id, which fails with `404`. The distinction matters for the client. A client polling its cache needs to tell "the server is up, and says my cache is gone" from "I could not reach the server" &mdash; the first means start a new cache, the second means try again later &mdash; and collapsing both into a failed request loses exactly that. This also matches `mode=end`, which likewise tolerates a cache-id the server does not have.

Servers should make the diagnostics in the `outcome` say **which** fate the cache met &mdash; never issued by this server, released by the client, or timed out after a period of not being used &mdash; because those point at very different problems. A cache-id the server never issued suggests the client is talking to a different server or instance than the one that issued it, or that the server has restarted. A cache the client released suggests something in the client tore down a cache another part of it was still using. Only the third is a timeout, and only the third is fixed by checking more often. A server that cannot distinguish these should say so rather than guess.

### Knowing what a request added

A client that uses an unsealed cache has to know, for each request that supplied resources, whether the server added them to the cache: if it did, the client refers to them by `url` from then on; if it did not, the client has to send them again. The HTTP status of the answer does not tell it:

* a request can be refused without anything being added: a `422` because the request is [too big for any cache](#when-a-request-is-too-big-for-any-cache), or because it [sent a large resource again](#re-sending-the-same-resource); a `404` because the cache is gone; or a `4xx` from a proxy that never passed the request on;
* a request can fail after its resources were added: the server adds them before it performs the operation, so an `$expand` of a value set that cannot be expanded fails with a `4xx` or `5xx`, but the resources it carried are in the cache.

So the server says, in the **`X-Cache-Added` HTTP response header**, on every answer to a request that carries an `X-Cache-Id` header, whatever its status:

* **`X-Cache-Added: true`.** The request supplied resources (as `tx-resource`, or as the primary `valueSet`/`codeSystem`), and the cache now holds all of them: those it added, and those it already held with the same type, `url` and `version`. This holds whether the operation then succeeded or not.
* **`X-Cache-Added: false`.** The request added nothing to the cache: it supplied no resources, or the cache is [sealed](#sealed-and-unsealed-caches), or the server refused the request, or the cache is gone. What the cache held before the request it still holds, unless the cache is gone.

A server adds the resources of one request all together or not at all, so there is no answer in which some were added and others were not. This includes a [batch](#batch-processing): the answer to the batch carries one `X-Cache-Added`, for the resources of the whole batch.

A client updates its record of what the cache holds from this header, and from nothing else:

* `true`: every resource the request supplied is in the cache;
* `false`: none of the resources the request supplied was added by it;
* no header: the answer did not come from a server that supports this header. It came from a server that predates it, or from something between the client and the server, such as a proxy or load balancer reporting that the server failed or did not answer in time. The client does not know whether the resources were added, and treats the request as [one that got no answer](#asking-what-a-cache-holds).

A server sends `X-Cache-Added` on every answer to a request with `X-Cache-Id`, including those it makes before it reads the request body, such as the `404` for a cache it does not have. Something in front of the server that answers a request itself, without passing it on (a load balancer that is too busy, or is stopping), may send `X-Cache-Added: false`, because nothing was added. One that passed the request on and does not know what happened to it (the server failed, or did not answer in time) must not send the header.

`$cache-control` with `mode=start` carries no `X-Cache-Id`, and needs no `X-Cache-Added`: a `start` either creates the cache with all the resources it front-loads, or is refused and creates no cache.

### Asking what a cache holds

A client that uses an unsealed cache keeps its own record of what the cache holds, so that it knows which resources it can refer to by `url` and which it still has to send. It builds that record from the answers to its requests, as [`X-Cache-Added`](#knowing-what-a-request-added) reports them.

That record is only as good as the client's knowledge of what happened to each of its requests, and there are cases where the client does not know:

* **A request that got no answer from the server.** A request that carried a resource timed out, or its connection was dropped, or the answer came from something between the client and the server (a proxy reporting that the server failed or took too long) and has no `X-Cache-Added` header. The server may have received the whole request and added the resource to the cache, or it may never have seen it. The client cannot tell which.
* **Requests on more than one thread.** A request that refers to a resource by `url` can reach the server before the request that carries the resource, if the two are sent at the same time (see [Sealed and unsealed caches](#sealed-and-unsealed-caches)). A client that makes requests from several threads has to be sure that a resource has arrived before any thread refers to it.
* **A record that was lost or is in doubt.** The client restarted part of itself, or shares a cache between components that each kept their own record.

In each case the client has a choice between two guesses, and both can be wrong. If it assumes the resource arrived and refers to it by `url`, and it did not arrive, the request fails &mdash; or worse, is answered using some other definition of that `url` that the server has of its own. If it assumes the resource did not arrive and sends it again, it pays for the upload a second time, which for a large code system is tens of megabytes, and a server may refuse a large resource that it already holds (see [Re-sending the same resource](#re-sending-the-same-resource)).

`mode=list` replaces the guess with the server's answer. The client sends the cache-id in the `X-Cache-Id` header, and the server reports what the cache holds:

* `valid = true`, `sealed`, and the number of resources the cache holds (`resource-count`), as for [`mode=check`](#keeping-a-cache-alive);
* a `resource` parameter for each resource in the cache, with two parts: `type`, the resource type (`CodeSystem`, `ValueSet`, `ConceptMap`), and `url`, the canonical url of the resource, with its version appended (`url|version`) when the resource has a version. A resource is identified in the cache by its type, url and version together, so the same `url|version` can be listed for two different types.

For example, a cache that holds one code system and one value set:

```json
{
  "resourceType": "Parameters",
  "parameter": [
    { "name": "cache-id", "valueId": "0b0c1a52-5c0e-4e11-9a3f-1d3d2a6c7e10" },
    { "name": "valid", "valueBoolean": true },
    { "name": "sealed", "valueBoolean": false },
    { "name": "resource-count", "valueUnsignedInt": 2 },
    { "name": "resource", "part": [
      { "name": "type", "valueCode": "CodeSystem" },
      { "name": "url", "valueCanonical": "http://example.org/fhir/CodeSystem/colors|1.0.0" }
    ] },
    { "name": "resource", "part": [
      { "name": "type", "valueCode": "ValueSet" },
      { "name": "url", "valueCanonical": "http://example.org/fhir/ValueSet/colors|1.0.0" }
    ] }
  ]
}
```

The rules that apply to `mode=check` apply here too:

* **Listing counts as use.** It resets the idle timer of the cache.
* **A cache the server does not have is not an error.** The response is HTTP `200` with `valid = false` and an `outcome` that carries the `cache-id-unknown` issue, and no `resource` parameters. The client's record is then wrong in a different way: the cache is gone, and the client should start a new one.

**The list is what the cache holds at the moment the server handles the request.** A resource carried by a request that the server has not finished receiving is not in it yet. A client should therefore ask only when it has no request in flight that adds to the cache: it waits for its own outstanding requests to be answered or to fail, and then asks. A client that makes requests from several threads has to arrange this for itself, for example by letting only one thread at a time send a request that adds to the cache, and holding its other requests to that server until that request has finished.

The list says which resources the cache holds, by type, url and version. It does not say what is in them. A client must not send two different resources with the same url and version (see [Re-sending the same resource](#re-sending-the-same-resource)), so within one client's cache the url and version are enough to identify the content.

A server that supports `$cache-control` but not `mode=list` rejects it as an unknown mode (HTTP `400`). A client that gets that answer has to fall back on one of the two guesses above, or start a new cache.

### Sealed and unsealed caches

The `start` call takes a `sealed` parameter (`valueBoolean`) that governs whether the cache may change after it is created:

* **`sealed = true` (the default).** The cache contains exactly the resources front-loaded in the `start` call, and nothing else. Resources sent inline on later `$validate-code`/`$expand` requests are used for that request but are **not** added to the cache; the cache never grows. This is the safe default: the contents of the cache are fixed and fully determined by the client at the moment it is created, so the server's behaviour for a given cache-id is stable and does not depend on the order or timing of subsequent requests.

* **`sealed = false`.** The cache grows: each resource the server sees under this cache-id &mdash; whether sent as `tx-resource` or as the primary `valueSet`/`codeSystem` &mdash; is added to the cache the first time it is seen, and is thereafter resolvable by reference. This is more convenient for a client that discovers the resources it needs incrementally rather than knowing them all up front, but it makes the cache a piece of mutable, shared server state.

A client that requests an **unsealed** cache takes on responsibility for the consequences of that shared, mutable state. In particular, it must ensure that its own requests do not race against each other in ways that produce unexpected results &mdash; for example, it should not issue overlapping requests that populate and read the same cache concurrently, because whether a given resource is present depends on whether the request that adds it has already been processed. Sealing the cache avoids this class of problem entirely, which is why it is the default.

### When the server drops a cache that grew too large

An unsealed cache grows with every new resource the client sends, and a server cannot hold an unbounded amount of state for each client. A server may therefore set a limit on how large one cache may grow (and on how much all its caches may hold between them). The limit, and how it is measured &mdash; for example, as the number of concepts in the cached code systems and value sets &mdash; is up to the server, and is usually configurable by whoever runs it.

When a request would take a cache over the server's limit, the server **drops the cache**, and does not perform the request. It answers in the same way as for any other cache it does not have:

* HTTP status **`404 Not Found`**;
* an `OperationOutcome` with a **single issue**, whose `details.coding` is [`cache-id-unknown`](CodeSystem-tx-issue-type.html) from `http://hl7.org/fhir/tools/CodeSystem/tx-issue-type`, and whose text says that the cache grew too large and has been dropped by the server, that the client should start a new cache, and that the operation requested has not been performed. A server may also identify the reason with a message id ([operationoutcome-message-id](http://hl7.org/fhir/extensions/StructureDefinition-operationoutcome-message-id.html)), but a client should key on the coded issue, not on the message id or the text.

This means:

* **The cache grew too large, and the server has dropped it.** Nothing is wrong with the request itself, or with the resources in it; the problem is the accumulated size of the cache.
* **The client should start a new cache.** It should forget what it believed the server held under the old cache-id, start a new cache with `$cache-control` `mode=start`, and send whatever the request needs again (as `tx-resource`, or front-loaded at `start`). A client that keeps its own record of what it has sent to the server must discard that record along with the old cache-id.
* **The operation that was requested has not been performed.** The client must send it again, with the new cache &mdash; it should not treat the error as the result of the `$validate-code` or `$expand` it asked for.

Later requests that carry the dropped cache-id fail in the same way, `404` with `cache-id-unknown`, and the server should say in the diagnostics that the cache was dropped because it grew too large (see [Implementation notes](#implementation-notes)).

A cache that grows too large again later can be replaced again in the same way. But a client that gets `cache-id-unknown` again straight after starting a new cache and resending the request &mdash; whether because the new cache is also too large, or for any other reason &mdash; should not keep starting new caches. It should report the problem, and either stop using a cache with that server for the rest of the session (sending the resources inline on every request) or fail the operation. A cache that cannot hold what a single request needs indicates that the server's limit is too low for that client, which is for whoever runs the server to change.

### When a request is too big for any cache

A request can also be too big for any cache on its own: the resources the request itself supplies (as `tx-resource`, or as the primary `valueSet`/`codeSystem`) are, by themselves, more than the server allows one cache to hold. Starting a new cache cannot fix this &mdash; the new cache would be dropped in the same way &mdash; so a `404` would only cost the client a retry that cannot succeed. A server may therefore refuse such a request as too costly instead, and keep the cache:

* HTTP status **`422 Unprocessable Entity`**;
* an `OperationOutcome` with an issue whose code is `too-costly` and whose `details.coding` is [`too-costly`](CodeSystem-tx-issue-type.html) from `http://hl7.org/fhir/tools/CodeSystem/tx-issue-type`, with text saying that the request's resources are more than one cache may hold.

This means:

* **The request is too big for any cache.** The problem is the size of what this request supplies, not the accumulated size of the cache.
* **The cache is kept.** The server has neither dropped nor changed it, and the cache-id remains valid for the client's other requests. The client should not start a new cache in response.
* **The operation that was requested has not been performed.** To get an answer, the client should send that request with its resources inline, without the cache-id, so that they are used for that request only and not cached; or reduce the resources it sends.

A `start` that would itself create a cache over the limit has no cache to drop: the server refuses it as too costly (`422`, with an issue whose code is `too-costly`), and does not create the cache.

### Batch processing

Some servers accept a **batch** of operations in a single call (for example, a batch of `$validate-code` invocations). A batch is not simply a convenience for pipelining unrelated requests: with respect to the cache it behaves as one unit, and the following rules apply when a batch is sent against a session (unsealed) cache:

* **The batch as a whole participates in the session.** The batch is treated as a single interaction with the cache; the individual entries within it do not each have their own cache status. There is no state in which one entry has been "added to the cache" while a sibling entry in the same batch has not &mdash; the batch's effect on the cache is all-or-nothing at the level of the batch, not the entry.

* **All supplied resources are populated before any entry is evaluated.** Every resource supplied anywhere in the batch &mdash; whether as a `tx-resource` or as an entry's primary `valueSet`/`codeSystem` &mdash; is added to the cache *first*, before any of the batch's actual validations (or expansions) are processed. This means an entry may refer &mdash; by `url` &mdash; to a resource that was supplied inline by a *different* entry, regardless of the order in which the two entries appear in the batch. A batch is therefore order-independent with respect to the resources it carries: the client does not have to arrange for a resource to be defined by an earlier entry than the one that uses it.

* **Resources are populated regardless of per-entry outcome.** A resource supplied by the batch &mdash; again, whether as a `tx-resource` or as a primary `valueSet`/`codeSystem` &mdash; is added to the cache even if the entry that carried it, or any other entry, is not processed successfully. Population of the cache is independent of the success or failure of the individual entries: a failing validation does not "roll back" the resources that entry (or the batch) contributed.

* **One `X-Cache-Added` for the batch.** Because the batch's effect on the cache is all-or-nothing, the answer to the batch carries one [`X-Cache-Added`](#knowing-what-a-request-added) header, which says whether the resources of the whole batch were added.

This batch front-loading is only relevant for **unsealed** caches, because it works by growing the cache: the resources one entry supplies become available to the others precisely because they are added to the shared cache. A sealed cache does not grow, so there is nothing to front-load and no cross-entry sharing &mdash; each entry's resources are used only for that entry, exactly as for any other request against a sealed cache.

### Re-sending the same resource

A client may send the same resource &mdash; identified by its `url` and `version` &mdash; more than once: when front-loading it at `mode=start`, and again on any later request (for an unsealed cache, where resources continue to be populated as they are seen). This is expected and harmless, and means a client does not have to track which resources it has already registered with a given cache.

The contract is that every copy sent under a given `url` + `version` **must be identical**. A client must **not** send two *different* resources that share the same `url` and `version`. Because the client guarantees this, the server is free to treat any copy as authoritative: it may keep the first copy it saw, keep the last, or keep any other &mdash; the choice is not observable to a conformant client, since all copies are by definition the same. A server **may**, but is not required to, verify that repeated copies are in fact identical and reject a request that redefines a `url` + `version` with different content; a client must not rely on such a check being performed.

### Versionless references and caching

Caching does not change *which* resource a reference resolves to, but it can make disagreements about resolution more visible and more damaging. When a client refers to a code system or value set **without a version** &mdash; either the primary resource or a dependency referenced from one cached resource to another &mdash; the server must decide which version is "the latest". If the client and the server do not resolve a versionless reference to the *same* version (for example, because they have different packages loaded, apply different "current version" rules, or were populated at different times), they will silently operate on different definitions.

Caching amplifies this in two ways. First, a resolution made once against the cache is reused for the life of the cache, so a single disagreement is "frozen in" and repeated across every request that uses that cache-id, rather than being re-evaluated (and possibly self-correcting) each time. Second, because the client refers to a cached resource by url alone after the first send, a versionless reference that the client believes points at one version may be resolved by the server to another, and the mismatch is invisible on the wire. Implementers should therefore **pin versions explicitly** on references between terminology resources wherever the exact version matters, rather than relying on client and server independently agreeing on what "latest" means; caching makes an existing versionless-resolution disagreement worse, not better.

### Implementation notes

* The cache holds resource **definitions**, not expansions. A value set sent with an inline `expansion` has that expansion cached as supplied.
* Caches are scoped to the endpoint (and FHIR version) they were started on; a cache-id from one endpoint is not valid on another.
* A request that carries an unknown cache-id (in the `X-Cache-Id` header) on `$validate-code`, `$expand`, or any other operation fails with HTTP `404` and the `cache-id-unknown` issue described above. By contrast, `mode=end` for a cache the server does not have is deliberately **not** an error: it returns `200`, because the client's intent &mdash; that the cache be gone &mdash; is already satisfied. Nor is `mode=check`, for the reasons given [above](#keeping-a-cache-alive), nor [`mode=list`](#asking-what-a-cache-holds).
* A server that applies an idle timeout should record why each cache-id it has retired went away, so that when a request later arrives carrying that id, it can say which of these things happened (released by the client, timed out, or [dropped because it grew too large](#when-the-server-drops-a-cache-that-grew-too-large)) rather than listing the possibilities. The wrong diagnosis here is expensive: an expiry and a cache the client released look identical on the wire, but one is fixed by checking more often and the other by fixing the client's lifecycle. A bounded, insertion-ordered record of the most recently retired cache-ids is enough; an id old enough to have fallen off the end reports as never issued, which is the honest answer once the server no longer knows.

See the [$cache-control OperationDefinition](OperationDefinition-cache-control.html) for the formal operation definition, and the [Terminology Issue Type code system](CodeSystem-tx-issue-type.html) for `cache-id-unknown` and the other terminology issue codes.
