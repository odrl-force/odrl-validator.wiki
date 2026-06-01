### Policy Model 

```
abstract class Policy {
  uid : IRI [0..1]
  profile : IRI [0..*]
  inheritFrom : IRI [0..*]
  conflict : ConflictStrategy [0..1]

  permission : Permission [0..*]
  prohibition : Prohibition [0..*]
  obligation : Duty [0..*]

  constraint:
    permission->size() + prohibition->size() + obligation->size() >= 1
}

class Set extends Policy

class Offer extends Policy {
  constraint:
    every permission, prohibition and obligation must have assigner [1..1]
}

class Agreement extends Policy {
  constraint:
    every permission, prohibition and obligation must have assigner [1..1]
    and assignee [1..1]
}

enum ConflictStrategy {
  odrl:perm
  odrl:prohibit
  odrl:invalid
}
```

### Rule Model 
```
abstract class Rule {
  uid : IRI [0..1]
  action : Action [1..1]
  target : Asset [0..1]
  assigner : Party [0..1]
  assignee : Party [0..1]
  constraint : Constraint [0..*]
}

class Permission extends Rule {
  target : Asset [1..1]
  duty : Duty [0..*]
}

class Prohibition extends Rule {
  target : Asset [1..1]
  remedy : Duty [0..*]

  constraint:
    consequence is not allowed
}

class Duty extends Rule {
  consequence : Duty [0..*]
}
```

### Constraint Model 

### Party Model 

### Action Model 

### Asset Model 