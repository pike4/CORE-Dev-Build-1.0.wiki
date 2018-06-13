XML files in CORE are organized by declaration type into different sections. The XML sections are enumerated below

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