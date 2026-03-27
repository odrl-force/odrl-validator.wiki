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

    A -. assignee .-> B[[Party]]
    A -- action --> C[[Action]]
    A -- asset --> D[[Asset]]

```

* Duty

* Prohibition

***

### Offer
MUST have one assigner property value

***

### Agreement

MUST have one assigner property value 
MUST have one assignee property value

***

### Action

```mermaid
%%{ init: { "theme": "neutral" } }%%
flowchart TD

    A[Action]

    A -.->|refinement 0..*| B[[Constraint]]
    A -->|includedIn 1| C[Action]
    A -.->|implies 0..*| D[Action]
```

***

### Constraint

```mermaid 
%%{ init: { "theme": "neutral" } }%%
flowchart TD

    A[odrl:Constraint]

    A --> B[uid: IRI]
    A -- leftOperand --> C[Left Operand]
    A -- operator --> D[Operator]
    A -- rightOperand -->  E[XOR]
    D --> F[rightOperand]
    D --> G[rightOperandReference]

    A -. unit .-> H[unit: IRI]
    A -.-> I[dataType]
    A -.-> J[status]

```
