Alert definitions
=======

##  Components
TODO

## Best Practices
TODO

## Expressions

#### WHERE Filter

On `Where filters`, the following format are accepted:

Type| Allowed | Operator | Notes | Example
:---- | :-------: | :------: | :----- | :--------
Regex | True | =~ | <ul><li>The tag key must be set with double quotes</li><li>Glob patterns are not allowed</li></ul> | "portName" =~ /eth.*/ 
Single | True | == | <ul><li>The tag key must be set with double quotes</li><li>Glob patterns are not allowed</li></ul> | "portName" == 'eth0/0'
Glob | False | -- | -- | --


#### Custom Expressions

When the user sets `Custom Expression = true` the expression must:

Description | Example
---- | ----
All `fields` configured on the `custom expression` must be the same type. Casts can be used | float("free")/float("total") *  100.00
