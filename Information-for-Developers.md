### Why is there more than one project?

Umlet is available as Swing Standalone application, Eclipse Plugin and GWT Application. It is a multi-module maven project with the following modules:
* **umlet-elements:** the shared code which mostly consists of element implementations
* **umlet-gwt:** the source code for UMLetino, the web version of UMLet
* **umlet-res:** resources of UMLet which should be placed on top level instead of within jars (e.g., to let the user change the palettes without unzipping jars)
* **umlet-standalone:** the Swing Standalone UMLet endpoint
* **umlet-swing:** the Swing specific UMLet code which is shared by the Eclipse Plugin and Standalone UMLet
* **umlet-eclipse-plugin:** the eclipse plugin project which is built with tycho. The maven build
makes sure everything is set up exactly as PDE/Tycho expect it.
* **umlet-eclipse-plugin-deps:** a helper module for the eclipse plugin which is required for the tycho interaction
* **umlet-eclipse-p2:** builds an Eclipse P2 repository to provide the eclise plugin as an update site.

If you're only interested in one platform, you can ignore unused modules.
* **UMLetino needs:** umlet-elements, umlet-gwt
* **UMLet Standalone needs:** umlet-elements, umlet-swing, umlet-standalone
* **UMLet Eclipse Plugin needs:** umlet-elements, umlet-swing, umlet-eclipse-plugin, umlet-eclipse-plugin-deps, umlet-eclipse-p2 (only if you need the update site)

***
### How to setup UMLet in my Eclipse IDE?

UMLet uses several generators and does some specific file copies to make the Eclipse Plugin module work, therefore the following setup steps are necessary to build UMLet:

1. You should use an Eclipse IDE with Maven integration (m2e) and Git integration (EGit).
  1. A good choice is the "Eclipse for RCP and RAP Developers" which comes with m2e and EGit and with the Plug-in Development Environment (PDE) which you need to debug the UMLet Eclipse Plugin.
  2. A useful setting is "Window -> Preferences -> Maven -> Hide folders of physically nested modules" to avoid "Open Type" from listing types multiple times
  3. If you see the error "Plugin execution not covered by lifecycle configuration" in the pom.xml files, you should install the appropriate connectors (they are used to tell Eclipse to do something if a Maven-Plugin is executed; e.g. if you use "add-sources" from the build-helper-plugin, you need the connector to tell Eclipse to add the src folder in the Eclipse project settings)
  4. If you want to debug the the GWT version (UMLetino), you should install the GWT Plugin (https://github.com/gwt-plugins/gwt-eclipse-plugin). Optionally you can also install the SDBG Eclipse Plugin (https://sdbg.github.io/), which enables debugging (using the SuperDev Mode) within Eclipse.
    1. Setup of SDBG Eclipse Plugin required adding the following line to the eclipse.ini: "-Dchrome.location=C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" (change to the path of the chrome browser executable on your system)
2. Afterwards clone this Git repository and use "Import -> Existing Maven Projects" to import the UMLet project and its modules.
3. Now you should see several compile errors because generated sources are missing. To generate those, make an initial maven build (e.g. by calling "mvn clean install" or using the "umlet-parent/launch/mvn clean install.launch")
4. Afterwards select all Umlet modules and press F5 (to be sure that the filesystem is synched with Eclipse)
5. Afterwards select all Umlet modules and press Alt+F5 -> OK to update the Maven Projects with the information from the pom.xml files
6. If you don't need the Eclipse plugin or the GWT version, uncomment the module entries in the parent-pom.xml and they won't be built

***

### How do I start the program from Eclipse?

use the launchers which are located in umlet-parent/launch/ to debug the different UMLet versions

***

### How do you create exe files?

Executables are created using http://launch4j.sourceforge.net
Download Launch4J, import the launch4j_project.xml file and you can create updated versions of the executable

The ico and pngs in several sizes can be created from one source image using https://iconverticons.com

***

### What must be done to release UMLet?

1. Update the version with "mvn changeVersion.launch" (updates pom.xml versions and MANIFEST.MF version in eclipse project)
2. Afterwards do a maven build with "mvn clean install.launch" (IMPORTANT: step 1 and 2 cannot be combined into one mvn call, otherwise some maven plugins such as tycho would still use the old version)
3. Check that all pom.xml files and the MANIFEST.MF contain the correct version
4. Create a new tag which contains the changes; either per command line or with Eclipse EGit the following way:
  1. commit (but do not push!) the changes to the local branch
  2. right mouse click on "umlet-parent" -> Team -> Advanced -> Tag ...
  3. enter a name for the tag and click "create tag and start push" -> Next -> Finish
5. Update version of master branch to next MAJOR.MINOR.BUGFIX-SNAPSHOT version (e.g. 14.3.0-SNAPSHOT, must have 3 parts and qualifier) and push it to the master branch

***

### How can I enable logging output in the compiled UMLet version?

1. Copy a log4j.properties file into the Umlet directory (same location as umlet.jar) (sample log4j.properties: https://github.com/umlet/umlet/blob/master/umlet-standalone/src/test/resources/log4j.properties)
2. start UMLet with the following command: `java -Dlog4j.configuration=file:log4j.properties -jar umlet.jar`

***

### What functions should be tested before each release (currently only manually)

Before every release the following parts of UMLet should be tested:
  * Batch-Start (eg: `-action=convert -format=pdf -filename=C:/*.uxf -output=C:\`) (there is also an Eclipse launcher in the Baselet project which also uses Headless Mode "-Djava.awt.headless=true" which should also work for batch mode)
  * starting with an uxf file as parameter (e.g. `java -jar umlet.jar palettes/Plots.uxf`) should open that file
  * Grouping and Selectionhandling of elements
  * Export to pdf and bmp
  * Custom Elements (make sure there are no compile errors)
  * Eclipse Plugin working
