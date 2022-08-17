# Compiling
Follow a few simple instructions and it's all good.

### Things You Should Know First
- [Default CompilerScript](https://github.com/mehditeymorian/JavaCompileEngine/blob/master/src/main/resources/CompilerScript.json) Only works if you saved **languages compilers or interpreters main folder** in Environment Variables.
- **Parameters** means *Inline Parameters* that you define in CompileTime for the program.

### How To Use
```java
        CompileResult compileResult = Compiler.builder() // use builder to create our compiler
                .fileAddress("[FILE-ADDRESS]") // full address of file that you want to compile
                .fileLanguage("[FILE-LANGUAGE]") // language of specified file
                .build().compile();
        
        compileResult.getCommands();    // Commands that executed to compile the given file
        compileResult.getCompileResultList();   // Result of each command's execution
        compileResult.getCompileState(); // State or ResultType of compile
        compileResult.getDuration(); // duration that takes to compile the given file
```
`fileLanguage()`, accept String. You can use **Compiler Class Constants** for setting *fileLanguage*. [Languages](https://github.com/mehditeymorian/JavaCompileEngine/wiki/Compiling#supported-in-default-compilerscript) that default CompilerScript recognize. \
**Note**: `fileAddress`, `fileLanguage` are neccessary to compile. it's obvious though 😀 \
Pretty easy, huh?😎

### Other Attributes (Optional)
- Parameters
```java
        CompileResult compileResult = Compiler.builder()
                .fileAddress("[FILE-ADDRESS]")
                .fileLanguage("[FILE-LANGUAGE]")
                .parameters("[PARAMETERS]") // <-------------------
                .build().compile();
```
- Exceed Time (Need to set `withExceedTime` to `true`. You can set `exceedTimeInMillis` for your desired amount. the default value of the **exceedTimeInMillis** is *5000 MS*.)
```java
        CompileResult compileResult = Compiler.builder()
                .fileAddress("[FILE-ADDRESS]")
                .fileLanguage("[FILE-LANGUAGE]")
                .withExceedTime(true)   // <-------------------
                .exceedTimeInMillis(500)    // <------------------- Unit=Milli Seconds - If you don't set this option, compiler use the default value(5000MS)
                .build().compile();
```

## Custom Compile And More Features
By Writing a **CompilerScript** you can compile any type of file you want. You write and order the commands and compile says *Yes, Sir!* ✅ [Link To Custom Compile](https://github.com/mehditeymorian/JavaCompileEngine/wiki/Custom-Compiling)

### Supported in Default CompilerScript
- Java
- Java11 (one line compiling)
- C
- Cpp
- Javascript
- Kotlin
- NodeJs
- Php
- Python3

### Compile States
- NOT_FINISHED (Still in Progress)
- TIME_EXCEEDED (The file couldn't be compiled in the set duration)
- TASK_FINISHED_EARLY (the compiling finished before time exceed)
- FINISHED (the compiling is finished)