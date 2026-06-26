This document defines the requirements that must be implemented in the ODRL validator.
```mermaid
---
config:
  theme: base
---
flowchart LR
    Policies["Set of ODRL Policies"]

    subgraph PreValidation["Pre-validation"]
        SyntaxCheck["RDF/Turtle Parsing"]
        PolicyCheck["Policy Detection\n(at least one odrl:Policy)"]

        SyntaxCheck --> PolicyCheck
    end

    subgraph ODRLValidator["ODRL Validator"]
        Atomization["Atomization"]
        Validation["ODRL Validation\n(Syntactic & Semantic)"]
        ConflictDetection["Conflict Detection"]

        Atomization --> Validation
        Validation --> ConflictDetection
    end

    Output["Output\n(Validation Results & Conflicts)"]

    Policies --> PreValidation
    PreValidation --> ODRLValidator
    ODRLValidator --> Output
```

## Cardinality ODRL model for atomic policies


| Class | Property | Cardinality | Type | Level |
|---|---|---|---|---|
| **Policy** | `uid` | 1 | IRI | MUST |
| Policy | `permission` / `prohibition` / `obligation` | ≥1 (across the three) | Rule | MUST |
| Policy | `profile` | 0..n | IRI | MAY (MUST if non-Core terms are used) |
| Policy | `inheritFrom` | 0..n | IRI | MAY |
| Policy | `conflict` | 0..1 | ConflictTerm | MAY (default `invalid`) |
| **Offer** | `assigner` | 1 | Party | MUST |
| **Agreement** | `assigner` | 1 | Party | MUST |
| Agreement | `assignee` | 1 | Party | MUST |
| **Asset** | `uid` | 0..1 | IRI | SHOULD |
| Asset | `partOf` | 0..n | AssetCollection | MAY |
| **AssetCollection** | `source` | 0..1 | IRI | MAY |
| AssetCollection | `refinement` | 0..n | Constraint | MAY |
| **Party** | `uid` | 0..1 | IRI | SHOULD |
| Party | `partOf` | 0..n | PartyCollection | MAY |
| **PartyCollection** | `source` | 0..1 | IRI | MAY |
| PartyCollection | `refinement` | 0..n | Constraint | MAY |
| **Action** | `refinement` | 0..n | Constraint | MAY |
| Action | `includedIn` | 1 (except `use` / `transfer`) | Action | MUST |
| Action | `implies` | 0..n | Action | MAY |
| **Constraint** | `uid` | 0..1 | IRI | MAY |
| Constraint | `leftOperand` | 1 | LeftOperand | MUST |
| Constraint | `operator` | 1 | Operator | MUST |
| Constraint | `rightOperand` XOR `rightOperandReference` | 1 (one or the other, never both) | literal / IRI / RightOperand (or list, for set operators) | MUST |
| Constraint | `dataType` | 0..1 | datatype | MAY |
| Constraint | `unit` | 0..1 | IRI | MAY |
| Constraint | `status` | 0..1 | value | MAY |
| **LogicalConstraint** | `uid` | 0..1 | IRI | MAY |
| LogicalConstraint | `operand` | 1 (list) | list of Constraint | MUST |
| **Rule** | `action` | 1 | Action | MUST |
| Rule | `relation` (sub-property) | 0..1 | Asset | MAY |
| Rule | `function` (sub-property) | 0..n | Party | MAY |
| Rule | `failure` (sub-property) | 0..n | Rule | MAY |
| Rule | `constraint` | 0..n | Constraint / LogicalConstraint | MAY |
| Rule | `uid` | 0..1 | IRI | MAY |
| **Permission** | `target` | 1 | Asset | MUST |
| Permission | `assigner` | 0..1 | Party | MAY |
| Permission | `assignee` | 0..1 | Party | MAY |
| Permission | `duty` | 0..n | Duty | MAY |
| **Prohibition** | `target` | 1 | Asset | MUST |
| Prohibition | `assigner` | 0..1 | Party | MAY |
| Prohibition | `assignee` | 0..1 | Party | MAY |
| Prohibition | `remedy` | 0..n | Duty | MAY |
| **Duty** | `target` | 0..1 | Asset | MAY |
| Duty | `assigner` | 0..1 | Party | MAY |
| Duty | `assignee` | 0..1 | Party | MAY |
| Duty | `consequence` | 0..n | Duty | MAY (only if referenced by `duty` / `obligation`) |


## Policy Structure and Typing Requirements

Abstract metamodel used to derive SHACL shapes:
```
Policy = Policy(uid?, profile*, inheritFrom*, conflict?, (permission | prohibition | obligation)+)
Set <: Policy
Offer <: Policy with assigner required in rules
Agreement <: Policy with assigner and assignee required in rules
```

- [x] **R01 – A policy must include at least one rule (permission, prohibition or duty)**  

  Test valid: Sample001

  Test invalid: Sample002

- [x] **R02 – A policy must be identified by an IRI.**  

  Test valid: Sample003

  Test invalid: Sample004

- [x] **R03 – Every policy most have at most one conflict strategy.**  

  Test valid: Sample0

  Test invalid: Sample0

- [x] **R04 – An offer policy must include assigner in rules.**  

  Test valid: Sample017, Sample018

  Test invalid: Sample006

- [x] **R05 – An agreement policy must include assigner and assignee in rules.** 
 
  Test valid: Sample007, Sample008, Sample009, Sample010, Sample012, Sample013

  Test invalid: Sample011, Sample014, Sample019

- [x] **R06 –  (WARNING TYPED) ODRL Core conflict strategies can be used odrl:perm odrl:prohibit odrl:invalid.**  

  Test valid: Sample0

  Test invalid: Sample0

### Rule Validation

Abstract metamodel used to derive SHACL shapes:
```
Rule ::= Rule(uid?, action, target?, assigner?, assignee?, constraint*)

Permission <: Rule
  requires target
  allows duty*

Prohibition <: Rule
  requires target
  allows remedy*
  forbids consequence

Duty <: Rule
  allows consequence*
```
- [x] **R07 – Every rule must have exactly one action.**  

  Test valid: Sample016, Sample020, Sample021, Sample022, Sample023

  Test invalid: 

- [x] **R08 – Every Permission must have exactly one asset.**  

  Test valid: Sample020, Sample021, Sample032, Sample033, Sample034

  Test invalid: Sample031

- [x] **R09 – Every Prohibition must have exactly one asset.**  

  Test valid: Sample021, Sample033, Sample036

  Test invalid:

- [x] **R10 – No remedy can refer to a duty that includes a consequence duty.** 

  Test valid:  

  Test invalid: Sample073

### Constraints Validation

```

```

- [x] **R11 – Every constraint must have exactly one leftOperand.** 

  Test valid:  

  Test invalid: 

- [x] **R12 – Every constraint must have exactly one operator.** 

  Test valid:  

  Test invalid: 

- [x] **R13 – Every constraint must have exactly one rightOperand or rightOperandReference.** 

  Test valid:  

  Test invalid: 

- [x] **R14 – The values of the property rightOperandReference must be URIs.** 

  Test valid:  

  Test invalid: 

- [x] **R15 – Every value of the property odrl:datatype must be of type rdfs:Datatype.**
 
  Test valid:  

  Test invalid: 

- [x] **R16 – The values of every logical constraint must be constraints.** 

  Test valid:  

  Test invalid: 

- [ ] **R17 – (WARNING TYPED) ODRL operators can be used.**   
  `odrl:eq`, `odrl:gt`, `odrl:gteq`, `odrl:lt`, `odrl:lteq`, `odrl:neq`, `odrl:isA`, `odrl:hasPart`, `odrl:isPartOf`, `odrl:isAllOf`, `odrl:isAnyOf`, `odrl:isNoneOf`.

  Test valid:  

  Test invalid: 

- [ ] **R18 – (WARNING TYPED) ODRL logical constraints can be used logical operands.**  
  `odrl:and`, `odrl:or`, `odrl:xone`, `odrl:andSequence`. Each of these properties must contain a list of valid `Constraint` nodes. 
 
   Test valid: 

   Test invalid: 

### Party Validation

- [x] **R19 – Every PartyCollection with a refinement must have a odrl:source.**  

  Test valid: Sample007, 

  Test invalid: Sample011,

### Action Validation

- [x] **R20 –  (WARNING TYPED) ODRL actions can be used.**  

  Test valid: Sample0

  Test invalid: Sample0

### Asset Validation

- [x] **R21 – Every AssetCollection with a refinement must have a odrl:source.**  

  Test valid: Sample007, 

  Test invalid: Sample011,

## Consistency Requirements
- [ ] **R22 – A permission is incompatible with a prohibition over the same subject, action, and target**

- [ ] **R23 – An obligation is incompatible with a prohibition over the same subject, action, and target** 