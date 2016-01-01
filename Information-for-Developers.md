### Why is there more than one project?

Umlet is available as Swing Standalone application, Eclipse Plugin and GWT Application. It is a multi-module maven project with the following modules:
* Baselet is the Swing Standalone and Eclipse Plugin project
* BaseletGWT is the GWT based Web-Version
* BaseletElement is the project containing shared files

* umlet-eclipse-plugin: the eclipse plugin project which is built with tycho. The maven build
makes sure everything is set up exactly as PDE/Tycho expect it.
* umlet-eclipse-plugin-deps: a helper module for the eclipse plugin which is required for the tycho interaction
* umlet-elements: the shared code which mostly consists of element implementations
* umlet-gwt: the source code for UMLetino, the web version of UMLet
* umlet-res: resources of UMLet which should be placed on top level instead of within jars (e.g., to let the user change the palettes without unzipping jars)
* umlet-standalone: the Swing Standalone UMLet endpoint
* umlet-swing: the Swing specific UMLet code which is shared by the Eclipse Plugin and Standalone UMLet

***
### How to setup UMLet in my Eclipse IDE?

UMLet uses several generators and does some specific file copies to make the Eclipse Plugin module work, therefore the following setup steps are necessary to build UMLet:

1. You should have an Eclipse IDE with Maven integration (m2eclipse) and Git integration
1.1. If you want to debug the UMLet Eclipse Plugin, you should have the Plug-in Development Environment (PDE) installed
1.2. If you want to debug the the GWT version (UMLetino), you should install the GWT Plugin (https://github.com/gwt-plugins/gwt-eclipse-plugin) and optionally the SDBG Eclipse Plugin (https://sdbg.github.io/) to debug Umletino using the SuperDev Mode within Eclipse. Setup of SDBG Eclipse Plugin required adding the following line to the eclipse.ini: "-Dchrome.location=C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" (change to the path of the chrome browser executable on your system)

2. Afterwards clone this Git repository and use "Import -> Existing Maven Projects" to import the UMLet project and its modules.

3. Now you should see several compile errors because generated sources are missing. To generate those make an initial maven build (e.g. by calling "mvn clean install" or using the "umlet-parent/launch/mvn clean install.launch" which does the same

4. Afterwards you have to update the Maven Projects from the pom.xml files (using Alt+F5) to fix the remaining errors in the umlet-eclipse-plugin

***

### Some classes in the "com.baselet.plugin" package have errors.

The classes in this package represent the sourcecode of the eclipse plugin version of the program.
It seems that your Eclipse version has no Eclipse Plug-In development support.

To avoid these errors please download an Eclipse version with Eclipse Plug-In development support like
**Eclipse for RCP/Plug-in Developers** or **Eclipse Classic**

***

### How do I start the program from Eclipse?

* **Swing:** Run as Application ->  Java Application -> select Main.java (or use the "start" target from the ant-script "ant.xml")
* **Eclipse Plugin:** Run As ->  Eclipse Application (also read **Should BaseletElements be an Eclipse project dependency or linked src folder?**)
* **GWT:** Run As ->  Web Application -> select umletino.html

There are also preconfigured Eclipse .launch files in the **Baselet** project

***

### Should BaseletElements be an Eclipse project dependency or linked src folder?

As long as you don't want to debug the Eclipse Plugin or Custom Elements, it is more convenient to have a project dependency from **Baselet** to **BaseletElements**.

If you want to debug the Eclipse Plugin or Custom Elements, you must remove the dependency to **BaseletElements** and replace it by linking the **BaseletElements/src** folder as an additional src folder for **Baselet**.

This is necessary because of the different way Eclipse Plugins and the Custom Element compiler handle their dependencies.
This workaround is necessary until UMLet is migrated to a build tool like Maven which would be able to handle the dependencies in a way which works everywhere.

***

### I'm adding a CustomElement from the menu, but it shows many errors

Please follow the instructions in **Should BaseletElements be an Eclipse project dependency or linked src folder?** to develop CustomElements in Eclipse

***

### The ant-script "ant.xml" shows the following error: "ant.xml:69: Problem: failed to create task or type eclipse.refreshLocal"

The ant file only works in Eclipse and only if it running in the same JRE as the workspace.

Therefore right click on the target to run and select "Run As" ->  "External Tools Configurations"
Click on the "JRE" tab and select "Run in the same JRE as the workspace"

***

### GWT shows compile errors one some methods (like Arrays.copyOf)

* Please update to GWT 2.7.0 or newer, since 2.6.* is missing some Java classes which are used in UMLet (see https://github.com/umlet/umlet/pull/330)

***

### Do I need a JDK or can I compile UMLet using a JRE?

The JRE is enough to run the compiled UMLet, but for development and for starting UMLet using Eclipse launchers you should use JDK

***

### How do you create exe files?

Executables are created using http://launch4j.sourceforge.net

Download Launch4J, import the launch4j_project.xml file and you can create updated versions of the executable

***

### What functions should be tested before each release (currently only manually)

Before every release the following parts of UMLet should be tested:
  * Batch-Start (eg: "-action=convert -format=pdf -filename=C:/*.uxf -output=C:\") (there is also an Eclipse launcher in the Baselet project which also uses Headless Mode "-Djava.awt.headless=true" which should also work for batch mode)
  * Grouping and Selectionhandling of elements
  * Export to pdf and bmp
  * Custom Elements (make sure there are no compile errors)
  * Eclipse Plugin working
