1. Code-style
2. Lint-check


***

# 1. Code style

Fork [Square Code Style](https://github.com/square/java-code-styles) and run install.sh in the repository
Goto AndroidStudio Preferences > CodeStyle and choose SquareAndroid from the dropdown

# 2. Lint check
[Detek Intellij Plugin](https://github.com/arturbosch/detekt-intellij-plugin)
Clone repository
Build, `gradle buildPlugin`
Goto AndroidStudio Editor > Plugins > Install plugin from disk
Pick detekt-intellij-plugin\build\distributions\Detekt IntelliJ Plugin-[some-version-here].zip

Tools > Detekt. Enable detekt and select the configuration file: [repo]\detekt-configuration.yml

