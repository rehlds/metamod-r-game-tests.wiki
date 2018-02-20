## [![](https://i.imgur.com/ou0wy1S.png)](https://github.com/EpicMorgGames/metamod-r-game-tests/wiki/English-version) Back

## Build instructions
There are several software requirements for building rehlds:

1. [Java Development Kit \ JDK 7+](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
1. For Windows: [Visual Studio 2015](https://www.visualstudio.com/vs/older-downloads/) and [later](https://www.visualstudio.com/downloads/)
1. For Linux: [Intel C++ Compiler 13](https://software.intel.com/en-us/c-compilers) and later


### Checking requirements
#### JDK version
Windows<pre>&gt; %JAVA_HOME%\bin\javac -version
javac 1.8.0_25
</pre>

Linux
<pre>$ javac -version
javac 1.7.0_65
</pre>

#### Visual Studio
Help -> About

#### ICC
<pre>$ icc --version
icc (ICC) 15.0.1 20141023
</pre>

### Building
On Windows:
<pre>gradlew --max-workers=1 clean buildRelease</pre>

On Linux (ICC):
<pre>./gradlew --max-workers=1 clean buildRelease</pre>