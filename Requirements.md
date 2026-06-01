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
- [x] **R03 – An offer policy must include assigner in rules.**  
  Test valid: Sample017, Sample018
  Test invalid: Sample006
- [x] **R04 – An agreement policy must include assigner and assignee in rules.**  
  Test valid: Sample007, Sample008, Sample009, Sample010, Sample012, Sample013
  Test invalid: Sample011, Sample014, Sample019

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
- [x] **R05 – Every rule must have exactly one action.**  
  Test valid: Sample016, Sample020, Sample021, Sample022, Sample023
  Test invalid: 
- [x] **R06 – Every Permission must have exactly one asset.**  
  Test valid: Sample020, Sample021, Sample032, Sample033, Sample034
  Test invalid: Sample031
- [x] **R07 – Every Prohibition must have exactly one asset.**  
  Test valid: Sample021, Sample033, Sample036
  Test invalid:
- [x] **R08 – No remedy can refer to a duty that includes a consequence duty.** 
  Test valid:  
  Test invalid: Sample073

### Asset Validation

- [x] **R07 – Every AssetCollection with a refinement must have a odrl:source.**  
  Test valid: Sample007, 
  Test invalid: Sample011,

### Party Validation

- [x] **R08 – Every PartyCollection with a refinement must have a odrl:source.**  
  Test valid: Sample007, 
  Test invalid: Sample011,

### Action Validation

### Constraints Validation

Every constraint must have exactly one right operand

- [ ] **R0X – A constraint must include** `leftOperand`, `operator` and, `rightOperand` or `rightOperandReference`  
  Implementation: SHACL rule  
  Test: X

- [ ] **R0X – Constraint leftOperand values must belong to the allowed ODRL leftOperand list or be an instance of odrl:LeftOperand**  
  `odrl:absolutePosition`, `odrl:absoluteSpatialPosition`, `odrl:absoluteTemporalPosition`, `odrl:absoluteSize`, `odrl:count`, `odrl:dateTime`, `odrl:delayPeriod`, `odrl:deliveryChannel`, `odrl:elapsedTime`, `odrl:event`, `odrl:fileFormat`, `odrl:industry`, `odrl:language`, `odrl:media`, `odrl:meteredTime`, `odrl:payAmount`, `odrl:percentage`, `odrl:product`, `odrl:purpose`, `odrl:recipient`, `odrl:relativePosition`, `odrl:relativeSpatialPosition`, `odrl:relativeTemporalPosition`, `odrl:relativeSize`, `odrl:resolution`, `odrl:spatial`, `odrl:spatialCoordinates`, `odrl:systemDevice`, `odrl:timeInterval`, `odrl:unitOfCount`, `odrl:version`, `odrl:virtualLocation`, `foaf:age`  
  **Implementation:** SHACL rule
  **Test:** X

- [ ] **R0X – Constraint operators must belong to the allowed ODRL operator list**   
  `odrl:eq`, `odrl:gt`, `odrl:gteq`, `odrl:lt`, `odrl:lteq`, `odrl:neq`, `odrl:isA`, `odrl:hasPart`, `odrl:isPartOf`, `odrl:isAllOf`, `odrl:isAnyOf`, `odrl:isNoneOf`  
  Implementation: SHACL rule
  Test: X

- [ ] **R0X – LogicalConstraint must use only allowed logical operands and contain valid Constraint nodes**  
  `odrl:and`, `odrl:or`, `odrl:xone`, `odrl:andSequence`. Each of these properties must contain a list of valid `Constraint` nodes.  
  **Implementation:** SHACL rule
  **Test:** X

## Consistency Requirements
- [ ] **R0X – A permission is incompatible with a prohibition over the same subject, action, and target**

- [ ] **R0X – An obligation is incompatible with a prohibition over the same subject, action, and target** 