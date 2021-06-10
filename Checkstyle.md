Checkstyle:
1. install https://plugins.jetbrains.com/plugin/1065-checkstyle-idea

2. Idea settings
`File` -> `Settings` -> `Editor` -> `Code Style` -> (Unmark) `Detect and use existing file indents for editing`

2. Checkstyle Settings
`File` -> `Settings` -> `Tools` -> `Checkstyle`
```
Checkstyle version: 8.43
Scan Scope: All sources (including tests)
```

In `Configuration File` tab press `+` and fill:
```
Description: Custom checkstyle
Use a local Checkstyle file: {PROJECT_PATH}\checkstyle.xml
```

`Next` -> `Next` -> `Finish` -> `Apply`

`File` -> `Settings` -> `Editor` -> `Code Style` -> `Java` -> (options icon) `Scheme` -> `Import scheme` -> `Checkstyle configuration` -> {PROJECT_PATH}\checkstyle.xml -> `Apply`