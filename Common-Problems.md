### I want to export a large diagram, but the exported file is empty

Your JVM (Java Virtual Machine) needs more memory to convert such a large diagram. The following line starts UMLet with 1GB memory which should be enough for every diagram:
**javaw -Xms1024m -Xmx1024m -jar umlet.jar**

### How can I convert deprecated elements (red background and deprecation text when selected) to the non deprecated ones?


For simple and small diagrams I would suggest replacing the elements by hand (when replacing a specific element it's often useful to hold the Shift-key to disable sticking of relations temporarily).

For more complex or larger diagrams I suggest the following procedure:

The first step is to make sure the diagram which should be converted is at 100% zoom (otherwise Relations will not be on Grid after the conversion)

When you're looking at the UXF file, the main difference is that old elements have a class name as type and the new elements have a string as id.

OLD:
```
  <element>
    <type>com.umlet.element.Class</type>
    <coordinates>
      <x>160</x>
      <y>208</y>
      <w>128</w>
      <h>56</h>
    </coordinates>
    <panel_attributes>text</panel_attributes>
    <additional_attributes/>
  </element>
```
NEW:
```
   <element>
    <id>UMLClass</id>
    <coordinates>
      <x>160</x>
      <y>208</y>
      <w>128</w>
      <h>56</h>
    </coordinates>
    <panel_attributes>text</panel_attributes>
    <additional_attributes/>
  </element>
```

Therefore you can use the text-replace feature of any text editor to update old elements to new ones.

In the previous example this could be:
replace `<type>com.umlet.element.Class</type>` with `<id>UMLClass</id>`
which will convert old class elements to the new class element

The easiest way to find the IDs of the new elements is to enable the developer mode (File -> Options -> Developer Mode). Now when selecting an element, you will see its ID on the lower right corner.
The type of the deprecated type is not shown in v14.1 (you will have to look into the uxf to find it), but will be visible in v14.2+ to make migration easier

After the conversion of an UXF, I would suggest to open both diagrams and check if they look the same (as I said before some commands have changed such as setting text alignment)