# DOME Ontology Specification, v0.1 (draft)

**Status:** Draft for discussion. Nothing here is final. Every section ends with open questions; please argue with them.

**Goal:** A small, implementation-neutral description of an *ontology*: the object types, link types, Actions and permissions that sit between an organisation's data and the people and AI systems that use it. Any tool that reads and writes this format should be able to work with any other.

**Keywords:** "MUST", "SHOULD" and "MAY" are used in the sense of RFC 2119.

## 1. Concepts

| Term | Meaning |
| --- | --- |
| **Ontology** | A versioned set of object types, link types, Actions and permission rules for one domain |
| **Object type** | A kind of real-world thing (Customer, Case, Machine), described by properties |
| **Object** | One instance of an object type, identified by a primary key |
| **Property** | A typed attribute of an object type |
| **Link type** | A named, typed relationship between two object types |
| **Action type** | A validated, auditable way to change objects and links |
| **Marking** | A label on data (for example `PII` or `Restricted`) that controls who may see or use it |
| **Backing source** | A table or dataset that supplies the data for an object type |

Design principles:

1. **Meaning is separate from storage.** An object type is bound to a table, but renaming a column does not change the concept.
2. **All writes go through Actions.** Applications and AI agents do not write to objects directly.
3. **Every access decision is explainable and logged.**
4. **Small core, extensible edges.** Anything not needed by two independent implementations belongs in an extension.

## 2. Format

An ontology is a directory of YAML files (or one file) validated by a JSON Schema published with the spec. Identifiers (`apiName`) MUST match `^[A-Za-z][A-Za-z0-9_]{0,63}$` and are never reused once released.

```yaml
ontology: case-management
specVersion: "0.1"
version: 1.0.0
```

## 3. Object types

```yaml
objectTypes:
  - apiName: Case
    displayName: Case
    primaryKey: caseId
    source:
      dataset: cases            # table or dataset id
      keyColumn: case_id
    properties:
      caseId:   { type: string,   required: true }
      title:    { type: string,   required: true }
      status:   { type: enum,     values: [open, in_progress, closed], default: open }
      openedAt: { type: timestamp }
      notes:    { type: string,   markings: [Sensitive] }
    markings: []
```

**Property types (v0.1):** `string`, `integer`, `decimal`, `boolean`, `date`, `timestamp`, `enum`, `geopoint`, `list<T>`. Binary files and time series are out of scope for v0.1.

Rules:

- A primary key MUST be unique and non-null in the backing source.
- A property MAY carry markings that apply only to it (property-level security).
- Source columns that are not mapped to a property are invisible through the ontology.

**Open questions**

- Should interfaces (shared shapes across object types, such as "has a location") be in the core or an extension?
- How should object types backed by more than one source be described?

## 4. Link types

```yaml
linkTypes:
  - apiName: caseAssignedTo
    from: Case
    to: Person
    cardinality: many-to-one      # one-to-one | one-to-many | many-to-one | many-to-many
    source:
      dataset: cases
      fromKey: case_id
      toKey: assignee_id          # foreign key column, or a join table for many-to-many
```

Rules:

- A link MUST be visible to a user only if both endpoints are visible to that user.
- Many-to-many links MUST name a join dataset with a column for each endpoint.

**Open questions**

- Do links carry properties (for example `since`)? v0.1 says no.
- Direction: are links always directed, with inverse names generated?

## 5. Action types

An Action is the only way to write.

```yaml
actionTypes:
  - apiName: closeCase
    description: Close a case with a resolution.
    parameters:
      case:       { type: object<Case>, required: true }
      resolution: { type: string,       required: true, maxLength: 2000 }
    validation:
      - rule: "case.status != 'closed'"
        message: "The case is already closed."
    permission:
      allow: [role:case-manager]
      objectCheck: "case.assignee == user.id or role:supervisor"
    effects:
      - modify: { object: case, set: { status: closed, resolution: "$resolution" } }
      - notify: { channel: email, to: "case.owner", template: case-closed }
    audit: required
```

Execution rules:

1. The implementation MUST evaluate permission, then validation, then effects, in that order.
2. Effects that change objects MUST be atomic: all apply or none do.
3. Side effects such as notifications MUST run after the object changes commit, and MUST be retryable and idempotent.
4. Every execution MUST produce an audit record: who, which Action, parameters, outcome, timestamp and the decision that allowed it. If the audit store is unavailable and `audit: required` is set, the Action MUST fail.
5. Objects created by an Action MUST inherit the markings of the Action's inputs unless the Action declares otherwise.

Edits are stored in a **write-back layer** that overlays the backing source. Reads return source data with edits applied. How the overlay is stored is implementation-defined.

**Open questions**

- Expression language for `validation` and `objectCheck` (CEL, Rego, or a small custom grammar?).
- How are conflicting concurrent edits resolved: last write, optimistic version check, or both?
- Should AI agents call Actions through the same path, with a mandatory human-approval option?

## 6. Permissions and markings

Three layers, evaluated together:

1. **Roles** grant the right to use object types, Actions and ontology edits.
2. **Markings** restrict data: a user needs every marking on an object or property to see it.
3. **Object-level checks** (the `objectCheck` above) restrict by relationship, for example "only my own cases".

```yaml
markings:
  - name: Sensitive
    description: Personal or confidential information.
    grantedTo: [role:privacy-officer]
roles:
  - name: case-manager
    canRead: [Case, Person]
    canExecute: [closeCase]
```

**Propagation.** If a marking is on a source column, it MUST propagate to every property, derived dataset, object, link and AI answer built from that column, unless a declared, audited *declassification* step removes it. Implementations MUST be able to answer "why can this user see this value?".

**Open questions**

- How is propagation computed when lineage is only partly known (a tool that does not report lineage)? Fail closed?
- Can markings be conditional on the value (for example, only records from a given region)?

## 7. API surface

The spec defines semantics, not wire formats. A conforming implementation exposes, at minimum:

- `GET` objects by type and key; search with filters; follow links.
- `POST` Action execution, returning the audit record id.
- Read access to the ontology itself (object, link and Action types, markings).
- An event feed of object changes.

Implementations SHOULD also publish an OpenAPI description and an MCP server so AI agents can use the same permissioned access as people.

## 8. Versioning and compatibility

- The ontology has a semantic version. Removing or renaming an `apiName`, or narrowing a property type, is a breaking change.
- The spec itself is versioned. From v1.0 we promise not to break existing ontologies within a major version.
- Deprecated names stay resolvable for at least one major version.

## 9. Conformance (proposed)

| Level | Requires |
| --- | --- |
| **Reader** | Parse and validate ontology files; serve reads and search |
| **Writer** | Reader, plus Actions with validation, atomic effects and audit |
| **Secure** | Writer, plus markings with propagation and "why" explanations |

A public test suite will decide conformance. Writing it is one of our first issues.

## 10. Example: a tiny case-management ontology

```yaml
ontology: case-management
specVersion: "0.1"
version: 0.1.0
objectTypes:
  - apiName: Person
    primaryKey: personId
    source: { dataset: people, keyColumn: person_id }
    properties:
      personId: { type: string, required: true }
      name:     { type: string, required: true, markings: [Sensitive] }
  - apiName: Case
    primaryKey: caseId
    source: { dataset: cases, keyColumn: case_id }
    properties:
      caseId: { type: string, required: true }
      status: { type: enum, values: [open, closed], default: open }
linkTypes:
  - apiName: caseAssignedTo
    from: Case
    to: Person
    cardinality: many-to-one
    source: { dataset: cases, fromKey: case_id, toKey: assignee_id }
actionTypes:
  - apiName: closeCase
    parameters:
      case: { type: object<Case>, required: true }
    validation:
      - rule: "case.status != 'closed'"
        message: "The case is already closed."
    permission: { allow: [role:case-manager] }
    effects:
      - modify: { object: case, set: { status: closed } }
    audit: required
markings:
  - { name: Sensitive, grantedTo: [role:privacy-officer] }
roles:
  - { name: case-manager, canRead: [Case, Person], canExecute: [closeCase] }
```

## 11. Out of scope for v0.1

Time series and media, streaming objects, cross-ontology references, UI definitions (apps, dashboards), pipeline definitions, and a wire protocol. They may come later as extensions.

## 12. How to change this document

Open an issue or a pull request. Anything substantial goes through an RFC (see `CONTRIBUTING.md`). Credit for ideas is given by name in the changelog.
