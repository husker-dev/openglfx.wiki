
JavaFX adapts to each platform by choosing the best way to display content. This is called a ```pipeline```

Currently it only supports 3 pipelines:
  - OpenGL
  - DirectX
  - Software

---
You can specify JavaFX rendering pipeline by setting following property before initializing:
```java
System.setProperty("prism.order", "es2");
```
```java
System.setProperty("prism.order", "es2,d3d,sw");
```
Or in launch parameters:
```
-Dprism.order=es2
```
---
It's good practice to set two or more pipelines - one of them may be not supported on device. Here is a support comparison:

  |                       |    OpenGL (es2)     |    DirectX (d3d)   |    Software (sw)
  | --------------------- | :-----------------: | :----------------: | :----------------:
  | Windows               | :x:*                | :heavy_check_mark: | :heavy_check_mark:
  | Linux (Unix)          | :heavy_check_mark:  | :x:                | :heavy_check_mark:
  | MacOS                 | :heavy_check_mark:**| :x:                | :heavy_check_mark:

```*``` - It may work (see instruction [here](https://github.com/husker-dev/openglfx/wiki/How-to-use-OpenGL-on-Windows))

```**``` - Apple says that **OpenGL** will remove soon and proposes to use **Metal**