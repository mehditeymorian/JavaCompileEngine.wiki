# Custom Compiling
What if you want to compile a file that there are not any commands to compile it in CompilerScript. What should you do? 😓

You need to write the CompilerScript yourself😨 and then give it to the JCE. check out [CompilerScript's guide](https://github.com/mehditeymorian/JavaCompileEngine/wiki/Compiler-Script) to learn how to write a CompilerScript. it's a piece of cake, I promise.😇

### How to use Our Written CompilerScript?
pretty easy. after writing it, pass it to the compiler with `compilerScriptPath` attribute.
```java
        CompileResult compileResult = Compiler.builder()
                .fileAddress("[FILE-ADDRESS]")
                .fileLanguage("[FILE-LANGUAGE]")
                .compilerScriptPath("[COMPILER-SCRIPT-PATH]")   // <-------------------
                .build().compile();
```
### Can I Add Custom Keywords To Compiler?
Yes, Of course. create a `List<String[]>` and add custom *key-value* to the list as the first element of *String[]* is *key* and the second element is *value*. `String[] keyValue1 = {"KEY","VALUE"}`. Then add the **customPairs** to the Compiler.   

**Note**: Remember **CustomPairs** only works if you set a custom **CompilerScript**.
```java
        CompileResult compileResult = Compiler.builder()
                .fileAddress("[FILE-ADDRESS]")
                .fileLanguage("[FILE-LANGUAGE]")
                .compilerScriptPath("[COMPILER-SCRIPT-PATH]")   
                .customPairs(keyValues)     // <-------------------
                .build().compile();
```

### I Need A More Customized Compiler!
Well, I think I did a pretty good damn work here but if you think it's not what you want, We've got good news for you.
You can use **processing package** and **compiler utils** and write a Custom Compiler YourSelf. So go ahead and give it a try. GoodLuck✌️

### Links
- [Compiler Utils](https://github.com/MohammadNik/JavaCompileEngine/tree/master/src/main/java/jce/compiling/utils)
- [Processing Package guide](https://github.com/MohammadNik/JavaCompileEngine/wiki/Processing)