# Namespace and Meta Functionality

This library provides introspection functions and namespace query functions which can be particularly of use for testing libraries.

## `.ns.get`

This function gets the contents of the specified namespace and returns them fully qualified (i.e. so they can be used with `get`).

Example:

```q
q) .ns.get `.ns
`.ns.get`.ns.flatten`.ns.resolveFunctionName`.ns.isSet`.ns.getFunctionArguments
```

## `.ns.flatten`

This function returns the namespace contents and the contents of any child namespace recursively until no more namespaces are found.

```q
q).ns.flatten `.os
`.os.type`.os.init`.os.run`.os.availableCommands`.os.w.mkdir`.os.w.rmdir`.os.w.pwd`.os.w.rm`.os.l.mkdir...
```

## `.ns.resolveFunctionName`

This function attempts to resolve the supplied function _body_ back into the declared function name. Can be very useful when debugging.

Example:

```q
q) .bb.testFunc:{1+`a}
q) .bb.testFunc[]
{1+`a}
'type
+
1
`a
q)) .ns.resolveFunctionName .z.s
`.bb.testFunc
```
## `.ns.isSet`

This function checks the specified reference to see if it exists in the process

## `.ns.getFunctionArguments`

This function returns the arguments required for the specified function.
