### PawScript Language Manual
# Statements

| Category   | Type                              | Example        |
|------------|-----------------------------------|----------------|
| Assignment | **Direct Assignment**             | x: 3           |
| Assignment | Indirect Assignment               | {~hasName}: 3  |
| Assignment | **Direct Unpacking Assignment**   | (x, y): ~listVal |
| Assignment | Indirect Unpacking Assignment     | ~templateList: ~listVal |
| Implied set_result | **Set Result to Retrieved Value** | ~x     |
| Implied set_result | **Set Result to Retrieved Value with Accessor** | ~x 2 |
| block      | Direct Block Execution            | (echo "Hi"; greet "Alice") a1, a2 |
| block      | Indirect Block Execution          | {~blockValue} a1, a2 |
| invocation | **Direct Command Invocation**     | echo "Hello", a2 |
| invocation | **Direct Macro Invocation**       | greet "Alice", a2 |
| invocation | Direct Anonymous Macro Invocation | {macro (echo "Hello")} a1, a2 |
| invocation | Indirect Anonymous Invocation     | {~myMacro} a1, a2 |
