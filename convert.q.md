# Type Conversion Functions

This library provides conversions between different internal types and JSON types.

## `.convert.msToTimespan` / `.convert.timespanToMs`

Converts between milliseconds and Timespan

## `.convert.epochMsToTimestamp` / `.convert.timestampToEpochMs`

Converts between a kdb Timestamp and JSON-compatible date/time.

```
js) new Date().getTime()
js) 1489596941059
```

```
q) .convert.epochMsToTimestamp 1489596941059
2017.03.15D16:55:41.059000064
q) .convert.timestampToEpochMs 2017.03.15D16:55:41.059000064
1489596941059
```

```
js) new Date(1489596941059)
js) Wed Mar 15 2017 16:55:41 GMT+0000 (GMT Standard Time)
```

## `.convert.hsymToString` / `.convert.stringToHsym`

Converts between a standard kdb file path type and a string. This can be useful for files you load with `get` (which requires a file path type) and `system "l"` which requires a string.
﻿
## `.convert.ipOctalToSymbol`

Converts an IP address in octal form to the standard IPv4 address layout as a symbol.

```q
q) .z.a
167837945i
q) .convert.ipOctalToSymbol .z.a
`10.1.0.249
```

## `.convert.listToString`

Converts a list into a string, separated by commas, useful for logging to the console. This function has higher performance than `.Q.s1` for printing lists.

```q
q) .convert.listToString `a`b`c
"a, b, c"
q) .convert.listToString 1 2 3
"1, 2, 3"
```
​