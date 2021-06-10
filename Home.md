Checkstyle:
1. установка todo

2. 
`File` -> `Settings` -> `Editor` -> `Code Style` -> (Unmark) `Detect and use existing file indents for editing`

2. Settings
File -> Settings -> Tools -> Checkstyle 
Checkstyle version: 8.43
Scan Scope: All sources (including tests)

In `Configuration File` tab press `+`
```
Description: Custom checkstyle
Use a local Checkstyle file: {PROJECT_PATH}\checkstyle.xml
```

Next -> Next -> Finish

-> Apply

File -> Settings -> Editor -> Code Style -> Java
Scheme ( options icon) -> Import scheme -> Checkstyle configuration -> {PROJECT_PATH}\checkstyle.xml
-> Apply