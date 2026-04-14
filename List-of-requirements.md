# List of Requirements

This document defines the requirements that must be implemented in the ODRL validator.

## Functional requirements

- [ ] **R01 – A policy must include at least one rule (permission, prohibition or duty)**  
  **Implementation:** SHACL rule  
  **Test:** X, X, X

### Constraints Validation

- [ ] **R0X – A constraint must include** `leftOperand`, `operator`, and `rightOperand`   
  **Implementation:** SHACL rule  
  **Test:** X

- [ ] **R0X – Constraint operators must belong to the allowed ODRL operator list**   
  `odrl:eq`, `odrl:gt`, `odrl:gteq`, `odrl:lt`, `odrl:lteq`, `odrl:neq`, `odrl:isA`, `odrl:hasPart`, `odrl:isPartOf`, `odrl:isAllOf`, `odrl:isAnyOf`, `odrl:isNoneOf`  
  **Implementation:** SHACL rule
  **Test:** X