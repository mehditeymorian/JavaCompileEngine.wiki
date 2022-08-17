# Tester Compiler
If you ever want to create a programming contest compiler, you need to test competitors codes. so you need an ability to do that. We don't have a specific Class for Testing because of some reasons but JCE is flexible enough to create one.🙌

## Get Started
first of all, you need to write a Custom CompilerScript([How To Write A CompilerScript](https://github.com/mehditeymorian/JavaCompileEngine/wiki/Compiler-Script)).
I only wrote the script for **java** but you are free to do it for any language. If you need help writing your own script, [fill an issue](https://github.com/mehditeymorian/JavaCompileEngine/blob/master/CONTRIBUTING.md).   

Here is the java script for testing
```json
[
  {
    "language": "java-compile",
    "needCleanup": false,
    "commands": ["javac {FPF}"]
  },

  {
    "language": "java-test",
    "needCleanup": false,
    "commands": ["java -cp {PPF} {FN}{PA}"]
  }
]
```

and Here is the code 
```java
@Builder
public class Tester {
    private List<String[]> tests;
    private String fileAddress;
    private String compilerScript;
    public static final String JAVA_COMPILE = "java-compile";
    public static final String JAVA_TEST = "java-test";

    // constructors

    public void  test() throws InterruptedException {
        compileTheFile();
        
        // check if the file is compiled or not then continue
        
        innerTest();
        
        Compiler.cleanup(new String[]{String.format("%s.class", Pathify.of(fileAddress).fullAddressWithoutExt())});
    }
    
    private void compileTheFile() throws InterruptedException {
        Compiler.builder()
                .fileAddress(fileAddress)
                .fileLanguage(JAVA_COMPILE)
                .compilerScriptPath(compilerScript)
                .build().compile();
    }
    
    private void innerTest() throws InterruptedException {
        for (String[] test : tests) {
            String parameter = test[0];
            String expectedResult = test[1];
            CompileResult compileResult = testWithParameter(parameter);

            String actualResult = String.join("\n", compileResult.getCompileResultList().values()).strip();
            printResult(expectedResult, actualResult, compileResult.getDuration());
        }
    }
    
    private CompileResult testWithParameter(String parameter) throws InterruptedException {
        return Compiler.builder()
                .fileAddress(fileAddress)
                .fileLanguage(JAVA_TEST)
                .parameters(parameter)
                .compilerScriptPath(compilerScript)
                .build().compile();
    }


    private void printResult(String expectedResult, String actualResult, long duration) {
        boolean testPassed = expectedResult.equals(actualResult);
        System.out.printf("----------------------------- %s -----------------------------\n",testPassed ? "TEST PASSED": "TEST FAILED");
        System.out.printf("----------------------------- DURATION->%d -----------------------------\n",duration);
        System.out.println("--------------- Expected Result --------------");
        System.out.println(expectedResult);
        System.out.println("--------------- Actual Result --------------");
        System.out.println(actualResult);
        System.out.println("----------------------------------------------------------\n");
    }
}

```
You can use it something like this
```java
        List<String[]> tests = new ArrayList<>();
        tests.add(new String[]{"2 3","5\n6"});
        tests.add(new String[]{"0 8","8\n0"});
        tests.add(new String[]{"1 1","2\n2"});

        Tester.builder()
                .tests(tests)
                .fileAddress("H:\\simpleProgram.java")
                .compilerScript("H:\\CompilerScript.json")
                .build().test();
```