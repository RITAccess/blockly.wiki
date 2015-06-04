* Blockly reads separate portions of code from top down when it exports to code.

## List of the amount of fields and values in each block in order
Note: It seems as if order does not matter, though if you have multiple of the same part (like multiple fields) then it does have some form of effect.  When order matters it's determined by value name (A B C)
### Logic
* type "controls_if" value="IF0" statement="DO0" (per elseif mutation = value="IF0" statement="DO1") (per else mutation = statement="ELSE")
* type "logic_compare" field="OP" value="A" value="B"
* type "logic_operation" field="OP" value="A" value="B"
* type "logic_negate" value="BOOL"
* type "logic_boolean" field="BOOL"
* type "logic_null"
* type "logic_ternary" value="IF" value="THEN" value="ELSE"

### Math
* type "math_number" field="NUM"
* type "math_arithmetic" field="OP" value="A" value="B"
* type "math_single" field="OP" value="NUM"
* type "math_trig" field="OP" value="NUM"
* type "math_constant" field="CONSTANT"
* type "math_number_property" field=PROPERTY value="NUMBER_TO_CHECK" (mutation divisor_input="true" = value="DIVISOR")
* type "math_change" field="VAR" value="DELTA"
* type "math_round" field="OP" value="NUM"
* type "math_on_list" field="OP" value="LIST"
* type "math_modulo" value="DIVIDEND" value="DIVISOR"
* type "math_constrain" value="VALUE" value="LOW" value="HIGH"
* type "math_random_int" value="FROM" value="TO"
* type "math_random_float"

### Lists
return to here later to deal with the mutators, these ones are a little more complex

* type "lists_indexOf" field="END" value="VALUE" value="FIND"
* type "lists_getIndex" field="GET" field="WHERE" value="VALUE" value="AT"
* type "lists_setIndex" field="MODE" field="WHERE" value="LIST" value="AT" value ="TO"
* type "lists_getSublist" field="WHERE1" field="WHERE2" value="LIST value="AT1" value="AT2"
* type "lists_split" field="MODE" value="INPUT" value="DELIM"
