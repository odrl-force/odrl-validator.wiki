This document defines the requirements that must be implemented in the ODRL validator.

## Functional requirements

- [x] **R01 – A policy must include at least one rule (permission, prohibition or duty)**  
  Implementation: SHACL rule  
  Test: X, X, X

### Asset Validation

### Party Validation

### Action Validation

### Constraints Validation

- [ ] **R0X – A constraint must include** `leftOperand`, `operator` and, `rightOperand` or `rightOperandReference`  
  Implementation: SHACL rule  
  Test: X

- [ ] **R0X – Constraint operators must belong to the allowed ODRL operator list**   
  `odrl:eq`, `odrl:gt`, `odrl:gteq`, `odrl:lt`, `odrl:lteq`, `odrl:neq`, `odrl:isA`, `odrl:hasPart`, `odrl:isPartOf`, `odrl:isAllOf`, `odrl:isAnyOf`, `odrl:isNoneOf`  
  Implementation: SHACL rule
  Test: X

### Rule Validation

<details>
    <summary><strong>Set</summary>
- [x] **R0X – **  
  Implementation: SHACL rule  
  Test: X, X, X
</details>

<details>
    <summary><strong>Offer</summary>
- [x] **R0X – **  
  Implementation: SHACL rule  
  Test: X, X, X
</details>

<details>
    <summary><strong>Agreement</summary>
- [x] **R0X – **  
  Implementation: SHACL rule  
  Test: X, X, X
</details>