## Building, Testing and Running OpenRefine

You will need:
* [OpenRefine source code](https://github.com/OpenRefine/OpenRefine)
* [Java JDK](http://java.sun.com/javase/downloads/index.jsp)
* Apache Maven
    * [https://maven.apache.org](http://maven.apache.org)
    * [Maven on Windows](https://maven.apache.org/guides/getting-started/windows-prerequisites.html)
* A Unix/Linux shell environment OR the Windows command line

From the top level directory in the OpenRefine application you can build, test and run OpenRefine using the <tt>./refine</tt> shell script (if you are working in a *nix shell), or using the <tt>refine.bat</tt> script from the Windows command line. Note that the <tt>refine.bat</tt> on Windows only supports a subset of the functionality, supported by the <tt>refine</tt> shell script. The example commands below are using the <tt>./refine</tt> shell script, and you will need to use <tt>refine.bat</tt> if you are working from the Windows command line.

If you are working from the Windows command line you must also install a Java JDK, and [set the JAVA_HOME environment variable](http:confluence.atlassian.com/display/DOC/Setting+the+JAVA\_HOME+Variable+in+Windows) (please ensure it points to the JDK, and not the JRE) and the MVN\_HOME environment variable. You may need to reboot your machine after setting these environment variables. If you receive a message <tt>Could not find the main class: com.google.refine.Refine. Program will exit.</tt> it is likely <tt>JAVA_HOME</tt> is not set correctly.

Ensure that you set your MAVEN_HOME environment variable, for example:

```MAVEN_HOME=E:\Downloads\apache-maven-3.5.4-bin\apache-maven-3.5.4\```

NOTE: You can use Maven directly, but running some goals in isolation might fail (try adding the `compile test-compile` goals in your invocation if that is the case).

To see what functions are supported by OpenRefine's build system, type
```
./refine -h
```

### Building
To build the OpenRefine application from source type:
```
./refine build
```

### Testing
Since OpenRefine is composed of two parts, a server and a in-browser UI, the testing system reflects that:

* on the server side, it's powered by [TestNG](http://testng.org/) and the unit tests are written in Java;
* on the client side, we currently do not have any tests. (We used to have some, but they relied on Windmill, which has ceased to work a long time ago.)

To run all tests, use:
```
./refine test
```
**this option is not available when using refine.bat**


If you want to run only the server side portion of the tests, use:
```
./refine server_test
```

### Running
To run OpenRefine from the command line (assuming you have been able to build from the source code successfully)
```
./refine
```

### Building Distributions (Kits)

The Refine build system uses Apache Ant to automate the creation of the installation packages for the different operating systems. The packages are currently optimized to run on Mac OS X which is the only platform capable of creating the packages for all three OS that we support.

To build the distributions type

```
./refine dist <version>
```
where 'version' is the release version.

## Building, Testing and Running OpenRefine from Eclipse
OpenRefine' source comes with Maven configuration files which are recognized by [Eclipse](http://www.eclipse.org/) if the Eclipse Maven plugin (m2e) is installed.

At the command line, go to a directory **not** under your Eclipse workspace directory and check out the source:

```
git clone https://github.com/OpenRefine/OpenRefine.git
```
As OpenRefine comes with some custom jars that need to be installed in Maven, run `./refine build` (or `refine.bat build` on Windows) to install these first. (This only needs to be done once on your system.)
Then in Eclipse, invoke the `Import...` command and select `Existing Maven Projects`. 

![Import a Maven project](images/Eclipse/eclipse-1.png)

Choose the root directory of your clone of the repository. You get to choose which modules of the project will be imported. You can safely leave out the `packaging` module which is only used to generate the Linux, Windows and MacOS distributions.

![Select maven projects to import](images/Eclipse/eclipse-2.png)

To run and debug OpenRefine from Eclipse, you will need to add an execution configuration on the `server` sub-project.
Right click on the `server` subproject, click `Run as...` and `Run configurations...`. Just pick the root directory of the project and use `exec:java` as a Maven goal.

![Add a run configuration with the exec:java goal](images/Eclipse/eclipse-3.png)

This will add a run configuration that you can then use to run OpenRefine from Eclipse.

### Testing in Eclipse

You can run the server tests directly from Eclipse. To do that you need to have the TestNG launcher plugin installed, as well as the TestNG M2E plugin (for integration with Maven). If you don't have it, you can get it by [installing new software](http://help.eclipse.org/galileo/index.jsp?topic=/org.eclipse.platform.doc.user/tasks/tasks-124.htm) from this update URL

```
http://beust.com/eclipse
```

Once the TestNG launching plugin is installed in your Eclipse, right click on the source folder ![](main/tests/server/src), select `Run As` -> `TestNG Test`. This should open a new tab with the TestNG launcher running the OpenRefine tests.

### Test coverage in Eclipse

It is possible to analyze test coverage in Eclipse with the `EclEmma Java Code Coverage` plugin. It will add a `Coverage as…` menu similar to the `Run as…` and `Debug as…` menus which will then display the covered and missed lines in the source editor.