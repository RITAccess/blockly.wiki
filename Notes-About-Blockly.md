* Blockly reads separate portions of code from top down when it exports to code.

## List of the amount of fields and values in each block in order
Note: It seems as if order does not matter, though if you have multiple of the same part (like multiple fields) then it does have some form of effect.  When order matters it's determined by value name
### Logic
* type "controls_if" value statement (per elseif mutation = value statement) (per else mutation = statement)
* type "logic_compare" field value value
* type "logic_operation" field value value
* type "logic_negate" value
* type "logic_boolean" field
* type "logic_null"
* type "logic_ternary" value value value

### Math
* type "math_number" field
* 
* 