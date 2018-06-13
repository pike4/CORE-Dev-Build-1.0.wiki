XML files in CORE are organized by declaration type into different sections. The top-level sections in a CORE XML file are listed below

### \<states>

Definitions for global states. For example, the section:
```XML
<states>
   <glob>
      <x value="200"/>
      <y value="200"/>
      <w value="400"/>
      <h value="400"/>
   </glob>
</states>
```
will define a global state "glob" with variables x,y,w,h.

### \<strings>

Definitions of global string variables. These can be expanded within the XML. For example, the section:
```XML
<strings>
   <DefaultImage>Assets/Sprites/ButtonDefault.png</DefaultImage>
</strings>
```

will define a global string variable `DefaultImage`. This variable can then be accessed using the `$` operator in subsequent XML sections:
```XML
<imageElement>
   <image>$DefaultImage</image>
</imageElement>
```
and
```XML
<imageElement>
   <image>Assets/Sprites/ButtonDefault.png</image>
</imageElement>
```
will be interpreted the same way by the XML parser

### \<events>

### \<eventHandlers>
The section for EventHandler definitions. [[Format for EventHandlers is found here|Event Handlers#XML Format]]