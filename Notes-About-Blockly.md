##Blocky Supported Versions
* IE 10+
* Chrome
* Firefox
* Safari
* Opera

##The order that Blockly reads blocks to export to code:
* Blockly reads separate portions of code from top down when it exports to code.
* After top to down blockly reads in the order left to right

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
* type "lists_create_empty"
* type "lists_create_with" (for each mutator it gives a value) value="ADD0" value="ADD1" value="ADD2" etc. (no mutators=no values)
* type "lists_repeat" value="ITEM" value="NUM"
* type "lists_length" value="VALUE"
* type "lists_isEmpty" value="VALUE"
* type "lists_indexOf" field="END" value="VALUE" value="FIND"
* type "lists_getIndex" field="GET" field="WHERE" value="VALUE" value="AT"
* type "lists_setIndex" field="MODE" field="WHERE" value="LIST" value="AT" value ="TO"
* type "lists_getSublist" field="WHERE1" field="WHERE2" value="LIST value="AT1" value="AT2"
* type "lists_split" field="MODE" value="INPUT" value="DELIM"

###Loops
* type "controls_repeat_ext" value="TIMES" statement="DO"
* type "controls_whileUntil" field="MODE" value="BOOL" statement="DO"
* type "controls_for" field="VAR" value="FROM" value="TO" value="BY" statement="DO"
* type "controls_forEach" field="VAR" value="LIST" statement="DO"
* type "controls_flow_statements" field="FLOW" 

###Text
* type "text" field="TEXT"
* type "text_join" (for each mutator it gives a value) value="ADD0" value="ADD1" value="ADD2" etc. (no mutators=no values)
* type "text_append" field="VAR" value="TEXT"
* type "text_length" value="VALUE"
* type "text_isEmpty" value="VALUE"
* type "text_indexOf" field="END" value="VALUE" value="FIND"
* type "text_charAt" (letter # and letter # from end: field="WHERE" value="VALUE" value="AT") (else: field="WHERE" value="VALUE")
* type "text_getSubstring" field = "WHERE1" field = "WHERE2" value = "STRING" value = "AT1" value = "AT2" (if you aren't looking for # then take out a value (AT1 and AT2))
* type "text_changeCase" field = "CASE" value="TEXT"
* type "text_trim" field="MODE" value="TEXT"
* type "text_print" value="TEXT"
* type "text_prompt_ext" field="TYPE" value="TEXT"

###Color
* type "colour_picker" field="COLOUR"
* type "colour_random"
* type "colour_rgb" value="RED" value="GREEN" value="BLUE"
* type "colour_blend" value="COLOUR1" value="COLOUR2" value="RATIO"

###Functions
mutation statements tell you how many arguments the function takes
* type "procedures_defnoreturn" field="NAME" statement="STACK" values in stack are ARG0, ARG1, etc.
* type "procedures_defreturn" field="NAME" statement="STACK" (if mutation statements="false" then no statement) value="RETURN"

