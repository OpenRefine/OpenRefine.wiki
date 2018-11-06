## Building, Testing and Running OpenRefine

You will need:
* [OpenRefine source code](https://github.com/OpenRefine/OpenRefine)
* [Java JDK](http://java.sun.com/javase/downloads/index.jsp)
* Apache Ant
    * [http://ant.apache.org](http://ant.apache.org)
    * [Ant on Windows](http://wiki.apache.org/ant/AntOnWindows)
* A Unix/Linux shell environment OR the Windows command line

From the top level directory in the OpenRefine application you can build, test and run OpenRefine using the <tt>./refine</tt> shell script (if you are working in a *nix shell), or using the <tt>refine.bat</tt> script from the Windows command line. Note that the <tt>refine.bat</tt> on Windows only supports a subset of the functionality, supported by the <tt>refine</tt> shell script. The example commands below are using the <tt>./refine</tt> shell script, and you will need to use <tt>refine.bat</tt> if you are working from the Windows command line.

If you are working from the Windows command line you must also install a Java JDK, and [set the JAVA_HOME environment variable](http:confluence.atlassian.com/display/DOC/Setting+the+JAVA\_HOME+Variable+in+Windows) (please ensure it points to the JDK, and not the JRE) and the ANT\_HOME environment variable (this is set up in a similar way to JAVA\_HOME, but should point to the <tt>Tools/Ant</tt> directory in OpenRefine's source code). You may need to reboot your machine after setting these environment variables. If you receive a message <tt>Could not find the main class: com.google.refine.Refine. Program will exit.</tt> it is likely <tt>JAVA_HOME</tt> is not set correctly.

NOTE: The Ant build is not designed to be run separately. It expects things to be set up by the shell script/batch file.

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
* on the client side, it's powered by [Windmill](http://www.getwindmill.com/) and the [functional tests are written in Javascript](http:wiki.github.com/windmill/windmill/javascript-tests);

To run the all tests requires you to have [Python](http://www.python.org/) and [Curl](http:curl.haxx.se/) installed on your machine and available in the path. Note that you don't need to have Windmill installed, the script will install it for you and build a proper Python [virtualenv](http://pypi.python.org/pypi/virtualenv) so that you don't have to worry about version collisions or polluting your existing Python installation.

To run all tests (server and client), use:
```
./refine test
```
**this option is not available when using refine.bat**


If you want to run only the server side portion of the tests, use:
```
./refine server_test
```

If you want to run only the client side portion of the tests, use:

```
./refine ui_test
```
**this option is not available when using refine.bat**

If you get an an error saying "No default or local profile has been set" from Windmill, add the following two lines to your <tt>~/.windmill/prefs.py</tt> file:

```
MOZILLA_BINARY='/usr/bin/firefox'                                                               
MOZILLA_DEFAULT_PROFILE='~/.mozilla/firefox/'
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

**TODO update what follows**

At the command line, go to a directory **not** under your Eclipse workspace directory and check out the source:

```
git clone https://github.com/OpenRefine/OpenRefine.git
```

Then in Eclipse, invoke the `Import...` command and select `Existing Maven Projects`. Choose the root directory of your clone of the repository. You get to choose which modules of the project will be imported. You can safely leave out the `packaging` module which is only used to generate the Linux, Windows and MacOS distributions.

![Select maven projects to import](images/Eclipse/eclipse-1.png)

Pick Existing Projects into Workspace

![](images/Eclipse/eclipse-2.png)

Locate the directory where you've checked out Google Refine. Eclipse should detect the sub-projects "grefine", "grefine-server", etc.

![](images/Eclipse/eclipse-3.png)

Locate the directory where you've checked out OpenRefine. Eclipse should detect the sub-projects "grefine", "grefine-server", etc.

Note that the above steps are already packaged for you if you look for the <tt>Refine.launch</tt> file in the <tt>server/IDEs/eclipse</tt> folder inside the OpenRefine source code.

### Testing in Eclipse

You can run the server tests directly from Eclipse. To do that you need to have the TestNG launcher plugin installed. If you don't have it, you can get it by [installing new software](http://help.eclipse.org/galileo/index.jsp?topic=/org.eclipse.platform.doc.user/tasks/tasks-124.htm) from this update URL

```
http://beust.com/eclipse
```

Once the TestNG launching plugin is installed in your Eclipse, right click on the source folder ![](main/tests/server/src), select "Run As -> TestNG Test". This should open a new tab with the TestNG launcher running the OpenRefine tests.

### Running from Eclipse

To execute, right click on that file, select "Run As...", then click on "Refine", this should run OpenRefine with the above parameters already set. After the first execution, this command should be updated automatically to your list of Run launches so you can find it there.