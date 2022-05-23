JavaFX does not have the OpenGL pipeline for Windows enabled by default due to incompatibility with some graphics cards and drivers. 

But you can force them to be included in the library.

---
To use OpenGL rendering pipeline on Windows, you can use two ways:

1. ## Use precompiled library
   > Compiled on JavaFX 16, may not work in future releases

   - Download OpenGL extension for Windows [[Download]](https://github.com/husker-dev/openglfx/raw/master/libs/javafx.graphics.win-es2.jar) 
   - Add file to the project as a default .jar library

2. ## Compile OpenJFX sources by yourself
   - Build sources using [official instruction](https://wiki.openjdk.java.net/display/OpenJFX/Building+OpenJFX)
   - Change line in ```build.gradle``` 

     From this:
      ```Groovy
      defineProperty("INCLUDE_ES2", IS_WINDOWS ? "false" : "true")
      ```
      To this
      ```Groovy
      defineProperty("INCLUDE_ES2", "true")
      ```
   - Compile project using gradle task
   - Add ```prism_es2.dll``` and ```javafx.graphics.jar``` to your project