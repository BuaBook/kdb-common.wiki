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

## `.ns.executeFuncWithDict`

This function allows you to execute functions from an input dictionary of those arguments. 

A good use case for this is a function that is exposed on a gateway process. Generally these require dictionary inputs (to allow arguments to be added by the gateway en-route to the underlying process). This function allows you to write the underlying function use standard arguments (e.g. `myGatewayFunc:{[arg1;arg2;arg3]`) and accept arguments into the gateway and translate between them.

The function also validates that all arguments required by the underlying function are present in the dictionary before execution. It can also deal with functions that require no arguments. In this case an empty dictionary (`()!()`) should be supplied.

Note that any elements on the dictionary that do not map to function arguments are ignored.

### Multi-Argument Example

```q
q) .jas.func:{[x1;x2] x1 + x2 }
q) .ns.executeFuncWithDict[`.jas.func; `x1`x2!4 5]
9
```

### No Argument Example

```q
q) .jas.noArgFunc:{ -1 ".jas.noArgFunc ran" }
q) .ns.executeFuncWithDict[`.jas.noArgFunc;()!()]
.jas.noArgFunc ran
-1
```

### Missing Arguments Example

```q
q) .jas.func:{[x1;x2] x1 + x2 }
q) .ns.executeFuncWithDict[`.jas.func; enlist[`x1]!enlist 1]
'MissingFunctionArgumentException (,`x2)
```

## `.ns.isSet`

This function checks the specified reference to see if it exists in the process

## `.ns.getFunctionArguments`

This function returns the arguments required for the specified function.