The aion Java kernel use [gradle](https://gradle.org/) as the repo build system.
You should be able to load the project with the IDE support the gradle build tool. For example, [IntelliJ IDEA](https://www.jetbrains.com/idea/), [Eclipse for java](https://www.eclipse.org/downloads/packages/release/kepler/sr1/eclipse-ide-java-developers)

### Load the aion project on IntelliJ IDEA
After installed the IntelliJ IDEA and download the aion repo from the github([See Build Aion kernel from source](https://github.com/aionnetwork/aion/wiki/Build-Aion-kernel-from-source)). You can load the project by the following steps:
* Click the **File** tab -> **New** -> **Project from the existing sources**
* Select the **aion repo folder** -> Click **OK**
* Select **Import project from external model** -> Select **Gradle** -> Click **Finish**
* You might be asked to open new window or use existing window if you have other IntelliJ IDEA project
* The IDE will run sync tasks for fetching all the project dependency

### Running/Debugging the Java kernel at local on IDE
* Click the Project tab -> Click the module **modBoot** under the module **aion**
* Click **src\[main\]** -> Right Click the **Aion** under the package **org.aion**
* Click **Run Aion.main()** or **Debug Aion.main()**
#### Note: you will need to set the argument input in the main method to clean up the gradle argument input, i.e. Add args = new String\[0\] in the first line of the main method.

### Debugging the Java kernel with remote node on IDE
Before debugging the remote node, you need to run a Java node with the remote debugging enabled.
* 
* Setup the break-point you want to debug the aion kernel
*
