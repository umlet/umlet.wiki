### Why is there more than one project?

Umlet is available as Swing Standalone application, Eclipse Plugin and GWT Application.

* Baselet is the Swing Standalone and Eclipse Plugin project

* BaseletGWT is the GWT based Web-Version

* BaseletElement is the project containing shared files

***
### Why are there compile errors in the BaseletElement project?

Some elements with a complex syntax use JavaCC to generate a parser for its content.
Therefore please run the main goal of BaseletElement/build.xml once to generate the missing classes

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

### How do I execute and debug the GWT version?

* Setup the GWT environment (Eclipse Plugin can be found here: https://github.com/gwt-plugins/gwt-eclipse-plugin)
* As the "Classic Dev Mode" support will be removed from all browsers soon (currently it still works on Chrome), use "Super Dev Mode" instead and use the Plugin https://sdbg.github.io/ to allow debugging within Eclipse
* Setup of SDBG Eclipse Plugin required adding the following line to the eclipse.ini: "-Dchrome.location=C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" (change to the path of the chrome browser executable on your system)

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
