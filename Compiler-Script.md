# Compiler Script
Compiler Script is a set of predefined orders and scripts that **JCE** understands and can compile them. A **CompilerScript** file type is **JSON** and consist of many FileScript.   
**Note**: The whole **CompilerScript** is a JSON array.   

### FileScript
FileScript is a set of proper commands and scripts that is necessary for compiling a file. It consists of attributes that are mentioned below.
- language (String) (**Required**) (*obvious*) 
- needCleanup (Boolean) (**Required**) (if compiling a file produce extra file and resource, it has to be cleaned after the compiling)
- commands (String[]) (**Required**) (commands for compiling the file e.g. `javac {FILE-ADDRESS}`)
- cleanupFiles (String[]) (**Required if** `needCleanup` is set to `true`) (address of files that need to be cleaned after compiling).

Here is an example of java FileScript
```java
  {
    "language": "java",
    "needCleanup": true,
    "commands": [
       "javac {FPF}",
       "java -cp {PPF} {FN}{PA}"
    ],
    "cleanupFiles": [
      "{PPF}{FN}.class"
    ]
  }
```
In the given example there are some keywords like `{PPF}`, `{FN}` and... Here's a table of default keywords that are defined in Compiler.   

Keyword | Value
------- | -----
{RCP} | **R**unning **C**lass **P**arent Path
{FPF} | **F**ull **P**ath of **F**ile
{PPF} | **P**arent **P**ath of **F**ile
{FN} | **F**ile **N**ame
{FE} | **F**ile **E**xtension
{PA} | **Pa**rameters

## [Default CompilerScript](https://github.com/mehditeymorian/JavaCompileEngine/blob/master/src/main/resources/CompilerScript.json)
Check out the compilerScript to see everythings.