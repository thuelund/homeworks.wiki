```
Author: thuelund
Branch: example-task
Commit: 103885d4370ddf771011aa7a64be7fd8fbc0963e
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Hello World! | Print correct string | Build succeeded | ✅ |
|  |  | Print "Hello World!" | ✅ |
|  |  | Style errors | ❌ |

# Encountered errors

<details><summary><b>Hello World! | Print correct string | Style errors</b></summary>

**`stderr`**
```apiblueprint
./hello.cpp:3:  Missing space before {  [whitespace/braces] [5]
./hello.cpp:6:  Could not find a newline character at the end of the file.  [whitespace/ending_newline] [5]

```

**`stdout`**
```
Done processing ./hello.cpp
Category 'whitespace/braces' errors found: 1
Category 'whitespace/ending_newline' errors found: 1
Total errors found: 2

```

--------

</details>

--------
With ❤️ from Homework Bot 🤖
