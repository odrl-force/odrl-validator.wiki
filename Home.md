Welcome to the odrl-validator wiki!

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
        Normalization["Normalization"]
        Validation["ODRL Validation\n(Syntactic & Semantic)"]
        ConflictDetection["Conflict Detection"]

        Normalization --> Validation
        Validation --> ConflictDetection
    end

    Output["Output\n(Validation Results & Conflicts)"]

    Policies --> PreValidation
    PreValidation --> ODRLValidator
    ODRLValidator --> Output
```


The requirements of the ODRL Validator 2.0 are in [docs/Requirements.md](https://github.com/odrl-force/odrl-validator/blob/main/docs/Requirements.md).