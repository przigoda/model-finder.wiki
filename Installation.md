# Installation

1. Install [Eclipse Modeling Tools](http://www.eclipse.org/downloads/packages/eclipse-modeling-tools/oxygenr)
2. Install _Xtext_ using _Help_ > _Install Modeling Components_
3. Install _Emfatic_ using _Help_ > _Install New Software_ > work with: http://download.eclipse.org/emfatic/update (must turn off the 
option "Group items by category")
4. Install _OCL Examples and Editors SDK_ using _Help_ > _Install New Software_ > --All Available Sites-- and search for OCL
5. Clone the code git of this GitHub project and create a new Eclipse project based on that directory (i.e., Create a workspace in that directory and import through _File_ > _Import_ > _General/Existing Projects into Workspace_)
6. Open `de.agra.emf.metamodels.SMTlib2extended/src/model/SMTlib2extended.genmodel`. Right-click on _SMTlib2extended_ and select _Generate Model Code_
7. For the use2ecore project you need to download the two files `antlr-4.7-complete.jar` and `antlr-runtime-4.7.jar` from the [ANTLR website](http://www.antlr.org/download.html) and copy them in the root of the `de.agra.emf.modelfinder.use2ecore` project.
The pre-compiled .java files are contained in the project. If you want to compile them on your own, use the `USE.g4` file in the use2ecore project. Note that in the latter case you additionally have to install _ANTLR 4 IDE 0.3.6 by Edgar Espina_ using the _Eclipse Marketplace_. Furthermore, the `build.properties` files (by default) expects a sub-folder called `src` in the use2ecore project, however, this folder would be empty when checking out the git and since git does support empty folders you maybe have to create this folder manually. Eclipse will inform you about a missing src folder with a message like: Project 'de.agra.emf.modelfinder.use2ecore' is missing required source folder: 'src'.

## z3-Java-API for solving SAT-instances 

Depending on your operating system you have to do:

### Windows

Download the newest Z3 version from [Z3 on github](https://github.com/Z3Prover/bin/tree/master/releases) - depending on your OS/Java/Eclipse version x86 or x64 - and unzip it. Next, copy the `com.microsoft.z3.jar` to the root of the `de.agra.emf.metamodels.SMTlib2extended` project. Furthermore, copy the `libz3.dll` and `libz3java.dll` to the root of the `de.agra.emf.modelfinder.encoding.tests` project. Now, you should be able to execute one of the JUnit test in `de.agra.emf.modelfinder.encoding.tests\src\de\agra\emf\modelfinder\encoding\impl\twoValuedOCL\examples\Tutorial.xtend`.

### Linux

The probably easiest way to make Eclipse able to find the Z3 bindings in order to run the examples is to start Eclipse with a bash file as follows:

```
#!/bin/bash
export ECLIPSE_HOME="/path/to/eclipse"
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/path/to/eclipse-workspace/de.agra.emf.metamodels.SMTlib2extended/"
$ECLIPSE_HOME/eclipse "$@"
```

This bash file obviously manipulates the `LD_LIBRARY_PATH` and add the SMTlib2extended folder to the search path for jar bindings. Therefore you have to download Z3 from [Z3 on github](https://github.com/Z3Prover/bin/tree/master/releases), choose the zip file for your system, and unzip to the `SMTlib2extended` folder. Pleate note that the *.so and *.a and *.jar files are expected to be in root folder and not in a subfolder.