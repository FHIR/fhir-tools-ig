This page records what changed in each release of this implementation guide. Releases are listed newest first.

Every published version remains available at `http://hl7.org/fhir/tools/[version]`, and the full publication record — including technical corrections — is in the [publication history](http://hl7.org/fhir/tools/history.html).

### 1.3.2 (2026-MM-DD)

**Other**

* Add `mode=list` to the [$cache-control](OperationDefinition-cache-control.html) operation, so that a client can ask what its cache holds when it can't be sure which of its requests arrived (see [Asking what a cache holds](terminology-caching.html#asking-what-a-cache-holds))
* Add the `X-Cache-Added` response header to the terminology caching protocol: every answer to a request with a cache-id says whether the request added the resources it supplied to the cache, so that a client doesn't have to work it out from the status (see [Knowing what a request added](terminology-caching.html#knowing-what-a-request-added))

### 1.3.1 (2026-12-01)

**New extensions**

* [mapping-reference](StructureDefinition-mapping-reference.html) — on `StructureDefinition.mapping`, a web page that describes the target of the mapping. `mapping.uri` identifies the target, and is often a logical URI that doesn't resolve; renderers link to this URL instead

**New IG parameters**

* `path-image-source` — a folder of diagram sources (PlantUML: `.plantuml`, `.puml`) that the IG publisher renders to SVG for pages to include. The base template declares `input/images-source` and `template/images-source`, replacing the template's own PlantUML step
* `instance-hyperlinks` — whether the HTML renderings of instances in JSON, XML and RDF have hyperlinks to the definitions of their elements and types (and to referenced resources): `yes` (the default), `no`, or `examples-only`. Turning them off can reduce the size of the implementation guide considerably

**Other**

* Revise terminology-caching page to deal with caches that grow too large, or when single requests are too large 

### 1.3.0 (2026-10-06)

The theme of this release is support for the reworked snapshot generation: two new extensions that record what the snapshot generator has done to an element, so that validators and renderers can act on it. It also adds IG parameters for multi-FHIR-version packages, the new artifacts page and accessibility checking, and corrects a code in the CDS Hooks indicator code system.

**New extensions**

* [type-profile-constraints](StructureDefinition-type-profile-constraints.html) — on a type profile in a snapshot element, records whether the constraints on the root of the profile (cardinality, value ranges, fixed and pattern values, invariants, bindings, mappings, must-support and must-have-value) have been merged into the element `full`y, `partial`ly or not at all (`none`), so a validator knows whether it still needs to check the root of the type profile. The codes are defined in the new [type-profile-constraints](CodeSystem-type-profile-constraints.html) code system
* [implied-type-slice](StructureDefinition-implied-type-slice.html) — marks a type slice the snapshot generator added so that a type slicing, which is always closed, still allows the types no other slice covers. The slice adds no constraints; renderers leave it out, and when a profile is derived from this one the slice is regenerated rather than inherited
* [inner-resource-profile](StructureDefinition-inner-resource-profile.html) — on `ImplementationGuide.definition.resource`, asserts that an element within the resource (e.g. a Bundle entry or a contained resource), identified by a FHIRPath, is valid against a given profile, so that tooling can test the parts of an example without a profile on the root resource or a `meta.profile` in the instance ([FHIR-43405](https://jira.hl7.org/browse/FHIR-43405))

**New IG parameters**

New codes in [ig-parameters](CodeSystem-ig-parameters.html):

* `[r4|r4b|r5|r6]-inclusion` — when generating the package for a specific FHIR version in a multi-FHIR-version IG, include this resource, and leave it out of the packages for all other versions. The counterpart of the existing `-exclusion` parameters
* `old-artifacts` — whether the artifacts page uses the old static layout (`true`) or the new dynamic filtered view (`false`, the default)
* `accessibility-checks` — turns on the HTML checks for the accessibility problems that can be found in the generated markup (warnings with ids starting `HTML_A11Y_`): images without alternative text, unlabelled form controls, links with no meaningful text, click handlers a keyboard cannot reach, dangling aria references, untitled frames and pages, and so on. These are based on the parts of the Section 508 / WCAG checklist that can be tested without a browser. Off by default; when on, local builds also get an accessibility check panel on each page that runs a fuller in-browser check, including colour contrast

**Changed content**

* [CDSIndicator](CodeSystem-CDSIndicator.html) — the code `error` was wrong, and is replaced by `critical`, which is the code CDS Hooks uses ([#14](https://github.com/FHIR/fhir-tools-ig/issues/14)). **Implementers using `error` need to change to `critical`**
* [tx-issue-type](CodeSystem-tx-issue-type.html) — the definitions of `not-in-vs` and `this-code-not-in-vs` are clarified: `not-in-vs` means the entire concept passed has failed validation, whereas `this-code-not-in-vs` means one particular code is not in the value set, though others might be
* [ig-parameters](CodeSystem-ig-parameters.html) — `r4b-exclusion` applies to any resource, not just profiles; `auto-oid-root` now refers to the [OID guidance](https://build.fhir.org/ig/FHIR/ig-guidance/oids.html) on assigning OIDs

**Documentation**

* The heading structure of the [page factories](page-factories.html) and [parameterized value sets](parameterized-valuesets.html) pages is corrected

### 1.2.0 (2026-09-15) 

The theme of this release is terminology ecosystem support: two new operations, a substantially extended set of terminology issue types, and the documentation that goes with them. It also brings the additional binding purposes into line with the changes made for R6.

**New operations**

* `$cache-control` ([Terminology Cache Control](OperationDefinition-cache-control.html)) — manages a terminology client cache on the server. A client that repeatedly validates or expands against the same value sets and code systems registers them once under a server-issued cache-id, and then refers to them by url on subsequent calls rather than re-sending them. The operation defines the `start`, `check` and `end` modes, sealed and unsealed caches, and the idle timeout behaviour
* `$compare` on ValueSet ([ValueSet Comparison](OperationDefinition-ValueSet-compare.html)) — determines the set relationship between the memberships of two value sets: equivalent, subset, superset, overlapping or disjoint. The comparison is over what the value sets mean, not over the structure of the resources. The server works from the definitions where it can, and expands only where it must; where the relationship cannot be soundly established the result is `indeterminate` rather than a guess

**New extensions**

* [validator-version](StructureDefinition-validator-version.html) — the validation tool stamps its own version and build date into the OperationOutcome it produces, so a report carries a record of what produced it. Validation results depend on the version of the tool, and a report can easily outlive the build that made it
* [resource-tla](StructureDefinition-resource-tla.html) — a short mnemonic code, historically a three letter acronym, for a resource type. Used as a compact abbreviation, for example when constructing identifiers or short cross-references. The code is not required to be exactly three characters

**New terminology issue types**

Seven codes added to [tx-issue-type](CodeSystem-tx-issue-type.html), so that every issue a terminology server returns can carry a coded reason:

* `not-supported` — the server understood the request but does not implement what it asks for. Repeating it against this server will not produce a different answer; another server may be able to give one
* `too-costly` — the server can work out the answer, but the answer is too large or expensive to produce. The client should narrow the request with a filter, or page through it
* `version-error` — the problem lies in the versions of the resources involved rather than in the code or the value set
* `business-rule` — the server declines to process content because of a rule it enforces about what it will accept, rather than because the content is invalid
* `cannot-determine` — the server was unable to determine the answer and is declining to give one rather than give one that may be wrong. This arises where an operation's outcome codes have no value meaning "unknown" — `$subsumes`, for instance. Clients must not read it as a negative answer
* `cache-id-duplicate` — the request carried more than one cache-id; a server has no way to choose between them
* `cache-id-unknown` — the cache-id the client supplied is not known to the server: never created, expired, or released. Distinct from a value set or code system genuinely not being found, so that a stale cache does not masquerade as an authoring error

**New IG parameters**

New codes in [ig-parameters](CodeSystem-ig-parameters.html):

* `incubator-ig` — directs the publisher to use an incubator IG's definitions of its resources in place of the definitions in the base specification. Currently supports `hl7.fhir.uv.testing` (TestPlan, TestScript, TestReport)
* `page-heading-level` — the heading level that the top heading of every generated page is moved to
* `narrative-heading-level` — the heading level that a resource's narrative is placed at when rendered into a page (default 3)
* `wcag-conformant` — indicates that the IG should be WCAG conformant, or at least more so
* `signatures-using-r6-method` — pre-adopts the R6 method of signing Bundles
* `infer-resource-conformance` — infers the conformance level for a resource in a CapabilityStatement from the maximum conformance expectation of the interactions and search parameters used within it
* `tx-unload-early` — unloads the terminology context before the HTML inspection phase to reclaim memory earlier. Only for very large IGs that are memory starved; conformance statement rendering will not work when it is set

**Changed content**

* [additional-binding-purpose](CodeSystem-additional-binding-purpose.html) has been reworked to align with the changes made in R6. `maximum` is now deprecated (it is equivalent to `required`); `current` is now displayed as "Current Binding (required)" and is joined by a new `current-extensible`; a new `best-practice` purpose is defined; and `preferred`, `ui`, `starter` and `component` are now children of a new abstract `open` purpose. The code system also now carries `notSelectable` and `status` concept properties. **Implementers should review any use of these codes** — the codes themselves are unchanged, but their hierarchy and status are not
* [type-operation](StructureDefinition-type-operation.html) — the context was wrong. It is corrected from `Extension` / `Extension.value` to `StructureDefinition`
* [view-hint](StructureDefinition-view-hint.html) — the definition is corrected: it is a complex extension, so `Extension.value[x]` is prohibited rather than required

**Documentation**

* New page: [Terminology Caching](terminology-caching.html) — the caching protocol, sealed and unsealed caches, keeping a cache alive, and the error handling. Documented here temporarily, pending a permanent home
* New page: [ValueSet Comparison](valueset-comparison.html) — what the comparison means, how servers should reason about it, and the diagnostics
* The [format extensions](format-extensions.html) page is corrected: the XML name, namespace and element-order extensions were moved into the tools canonical space some time ago, and the page still cited their old URLs. `json-primitive-choice`, `json-suppress-resourcetype`, `xml-choice-group`, `elementdefinition-date-rules`, `elementdefinition-string-format` and `implied-string-prefix` are now documented there
* The extension summary on the [home page](index.html) now covers `elementdefinition-string-format`, `resource-tla` and `validator-version`, and the usage contexts listed for `json-suppress-resourcetype` and `extension-style` are corrected

### 1.1.2 (2026-03-24)

Technical correction to 1.1.1.

* Correction to the representation of extension contexts in the `hl7.fhir.uv.tools.r4` package

### 1.1.1 (2026-03-22)

Technical correction to 1.1.0.

* Mark the CDS Hooks definitions as not experimental
* Tidy up conformance statements

### 1.1.0 (2026-03-03)

* Publish the `expansion-parameters` extension
* CDS Hooks QA corrections
* Add the `lang-pack` IG parameter

### 1.0.0 (2026-02-04)

* Add the `term-params-in-artifacts` parameter
* Add the R6 inter-version Requirements parameters
* Add `requirements-category-vs`
* Add the `strict-identifiers` and `toggle-changes` parameters

### 0.9.0 (2025-12-16)

* Support for Additional Resources
* Various documentation improvements

### 0.8.0 (2025-08-05)

* Further refinements to the CDS Hooks definitions

### 0.7.1 (2025-07-26)

* Regenerate the IG to include elements missing from the R3 and R4 snapshots for the CDS Hooks content

### 0.7.0 (2025-07-21)

* Fix the missing context on the `snapshot-source` extension
* Add the `type-profile-style` extension, which was missed in 0.6.0

### 0.6.0 (2025-07-20)

* UML diagrams
* More IG parameters
* Revise the CDS Hooks definitions
* TestPlan changes
* Add the snapshot extensions
* Deprecate the resources that moved to the Extensions Pack
* General QA

### 0.5.0 (2025-04-17)

* Fix the definition of additional bindings
* Add the `pin-canonicals` and `r5-bundle-relative-reference-policy` IG parameters
* Define parameterised value sets for testing

### 0.4.1 (2025-03-11)

Technical correction to 0.4.0.

* Fix the paths in the R4 sub-package

### 0.4.0 (2025-03-10)

* Routine update: new extensions and IG parameters
* Add the TestCases definition

### 0.3.0 (2024-10-27)

* Routine update, to publish the r4 sub-package

### 0.2.0 (2024-04-26)

* Routine update

### 0.1.0 (2023-12-19)

* First stable release
