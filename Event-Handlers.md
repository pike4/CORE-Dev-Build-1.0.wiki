Event handlers are an object class that attach to an entity or room, receive events, and respond with the appropriate action.

## XML Format

The argument format for all EventHandlers must first be defined in a `<eventHandlers>` section before they can be attached to an Entity. The format is:
```XML
<$NAME file ="$FILENAME">
   <type>$TYPE</type>
   <argNames>
      args
   </argNames>
   <format>
      argTypes
   </format>
</$NAME>
```

### \<argNames> and \<argTypes>
`<argNames>` is simply an ordered list of argument names that the eventHandler will accept.
`<argTypes>` is an ordered list of data types defining the argument list

for example:
```XML
<handleEvent file="a.lua">
   <argNames>
      <x/>
      <y/>
      <isOpen/>
   </argNames>
   <argTypes>
      <int/>
      <int/>
      <bool/>
   </argTypes>
</handleEvent>
```
would define an EventHandler with a prototype equivalent to:
`handleEvent(int x, int y, bool isOpen);`

### \<file>
The file to be run when triggered

### \<type>
`<type>` defines the kind of EventHandler this is and which context it will run in. There are currently two types of EventHandler:

#### script
An EventHandler that runs a lua script when triggered. Runs in the global context

#### entityScript
Runs a lua script when triggered. Runs in the context of an individual entity and has access to all of its data

## Usage
Once defined, an EventHandler can be attached to an Entity in this way:
