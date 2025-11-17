| Type | Truthy Values | Falsy Values |
| ---- | ------------- | ------------ |
| undefined |          | undefined    |
| nil  |               | nil          |
| bool | true          | false        |
| symbol | any         |              |
| int  | any non-zero  | 0            |
| float | any non-zero | 0.0          |
| string | any non-falsy | "" "0" "false" |
| block | any non-empty | ()          |
| list | any non-empty | empty list  |
