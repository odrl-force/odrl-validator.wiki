## ODRL Policy Structure

> - **Solid arrows** represent **mandatory** elements in the model.  
> - **Dotted arrows** represent **optional** elements in the model.  
> - **Subroutine-shaped nodes** indicate reusable or separately validated components.  

A Policy must either use ODRL terms OR declare a profile. In the last case, the profile property MUST be used to indicate the IRIs of the ODRL Profile(s).

```mermaid
%%{ init: { "theme": "neutral" } }%%
flowchart TD

    A[odrl:Policy]

    A --> B[uid: IRI]
    A --> C[odrl:Rule]
    C -. permission .-> D[[odrl:Permission]]
    C -. obligation .-> E[[odrl:Duty]]
    C -. prohibition .-> F[[odrl:Prohibition]]

    A -.-> G[profile: IRI]
    A -.-> H[inheritFrom: IRI]
    A -.-> I[conflict: ConflictTerm]
```

***

### Set

* Permission
```mermaid 
%%{ init: { "theme": "neutral" } }%%
flowchart TD

    A[odrl:Permission]

    A -. assignee .-> B[Party]
    A -- action --> C[Action]
    A -- asset --> D[Asset]
```

* Duty
* Prohibition

***

### Offer



***

### Agreement

***

### Constraint

```mermaid 
%%{ init: { "theme": "neutral" } }%%
flowchart TD

    A[odrl:Constraint]

    A -- leftOperand --> B[Left Operand]
    A -- operator --> C[Operator]
    A -- rightOperand -->  D[XOR]
    D --> E[rightOperand]
    D --> F[rightOperandReference]

    A -. unit .-> G[unit: IRI]
    A -.-> H[dataType]
    A -.-> I[status]

```
