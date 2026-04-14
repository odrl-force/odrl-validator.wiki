This document defines the requirements that must be implemented in the ODRL validator.

## Policy Structure and Typing Requirements

- [x] **R01 – A policy must include at least one rule (permission, prohibition or duty)**  
  Implementation: SHACL rule  
  Test: X, X, X

### Rule Validation

<details>
    <summary><strong>Permission</summary>
- [] **R0X – **  
  Implementation: SHACL rule  
  Test: X, X, X
</details>

<details>
    <summary><strong>Duties</summary>
- [] **R0X – **  
  Implementation: SHACL rule  
  Test: X, X, X
</details>

<details>
    <summary><strong>Prohibitions</summary>
- [] **R0X – **  
  Implementation: SHACL rule  
  Test: X, X, X
</details>

### Asset Validation

### Party Validation

### Action Validation

### Constraints Validation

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