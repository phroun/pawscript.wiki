### PawScript Language Manual
# Statements

## Possible Types of Statements - Simplified

| Category   | Type                              | Example        |
|------------|-----------------------------------|----------------|
| assignment | **Direct [[Assignment]]**             | `name: "Shelly"`   |
| invocation | **Direct [[Invocation]]**             | `echo "Her name is", ~name` |
| implied set_result | **Set [[Result\|Formal Result]] to Retrieved Value** | `~x`     |

## Possible Types of Statements - All Forms

> In the table below, a1 and a2 are placeholders for any type of [[argument|arguments]].  Some examples of actual arguments could be a literal number, a "literal sting", a ~varRetrieval, a brace expression, or named: versions of any of these.

| Category   | Type                              | Example        |
|------------|-----------------------------------|----------------|
| assignment | **Direct Assignment**             | `x: 3`           |
| assignment* | Indirect Assignment               | `{~hasName}: 3`  |
| assignment | **Direct [[Unpacking]] Assignment**   | `(x, y): ~listVal` |
| assignment | Indirect [[Unpacking]] Assignment     | `~templateList: ~listVal` |
| implied set_result | **Set Result to Retrieved Value** | `~x`     |
| implied set_result | **Set Result to Retrieved Value with Accessor** | `~x 2` |
| block      | Direct Block Execution            | `(echo "Hi"; greet "Alice") a1, a2` |
| block*      | Indirect [[Block\|block (type)]] Execution          | `{~blockValue} a1, a2` |
| invocation | **Direct [[Command\|Commands]] Invocation**     | `echo "Hello", a2` |
| invocation | **Direct [[Macro\|Macros]] Invocation**       | `greet "Alice", a2` |
| invocation* | Anonymous Macro Invocation        | `{macro (echo "Hello")} a1, a2` |
| invocation* | Indirect Anonymous Invocation     | `{~myMacro} a1, a2` |

## Brace Evaluation Happens First

> Brace expressions are processed first, and simplify down to their replacement value.

Because of this, the four statement types marked with an asterisk in the above table are not technically unique forms.  Below, we are using all-caps place-holders to demonstrate this.  These all-caps placeholders aren't actual code, but if you imagine the result of the brace expression being substituted in at that position, you can see that once they are processed these are fundamentally no different from Direct Assignment, Direct Block Execution, and two instances of Direct Macro/Command Invocation:

| Type       | Before Brace Evaluation | After Brace Evaluation |
|------------|-------------------------|------------------------|
| assignment | `{~hasName}: 3`         | "NAME_RESULT": 3       |
| block      | `{~blockValue} a1, a2`  | (BLOCK_RESULT) a1, a2  |
| invocation | `{macro (echo "Hello")} a1, a2` | MACRO_OR_CMD_RESULT a1, a2 |
| invocation | `{~myMacro} a1, a2`     | MACRO_OR_CMD_RESULT a1, a2 |

## Chaining Operator Illusions

> Beware of illusions, the following may appear at a glance to be one complex statement, but are actually not:

For more information, see [[Chaining Operators]].

| Example | Reality | Reason |
|---------|---------|--------|
| | | |
| if {eq ~x, 0} then echo "Zero" else ret | Three Statements | Then is normalized to "&": |
| | | if {eq ~x, 0} |
| | | & echo "Zero" |
| | | \| ret |
| | | |
| x: {add 1, 4} => y | Two Statements | The "=>" operator here is shorthand for: |
| | | x: {add 1, 4}   |
| | | y: {get_result} |
| | | |
| {add 1, 4} ~> mul 5 | Two statements | The "~>" operator here is shorthand for: | 
| | | add 1, 4        |
| | | mul {get_result}, 5 |
