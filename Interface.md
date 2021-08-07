# Interface of LPatternMatch.Core unit

LPatternMatch engine unit contains several types:
- `TLPMResult`
- `TLPMString`
- `TLPMChar`/`PLPMChar`
- `TLPMCapture`
- `TLPMMatchState`

# TLPMResult

Defined as Int32 type. Signals if there were any errors during execution of method.

If TLPMResult = 0, then there were no errors;
If it is != 0, then it is error code.

# TLPMString

Basic string type of LPM module. 

If Unicode switch is defined then TLPMString is UnicodeString, otherwise it is AnsiString.

# TLPMChar/PLPMChar

Basic character type of LPM module.

If Unicode switch is defined then TLPMChar is UnicodeChar, otherwise it is Char.

PLPMChar is defined as pointer to TLPMChar (basically it is C-string). But if Unicode is defined, then PLPMChar is `wchar_t*` on C-side.

# TLPMCapture

Packed record that represents capture. 

Fields:
| Field name | Type     | Description                                                         |
| ---------- | -------- | ------------------------------------------------------------------- |
| Init       | PLPMChar | Contains pointer to the char at source string, where capture starts |
| Length     | Int32    | Contains length of capture (length in chars, not in bytes)          |
| Position   | Int32    | Contains post-processed position of capture in source string        |

# TLPMMatchState

(Packed record); Main object, which is doing all the work under the hood.

Contains those fields:
| Field name | Type          | Remarks   | Description                                                                            |
| ---------- | ------------- | --------- | -------------------------------------------------------------------------------------- |
| SrcStart   | PLPMChar      | Read only | Contains pointer to the start of source string                                         |
| SrcEnd     | PLPMChar      | Read only | Contains pointer to the end of source string                                           |
| PEnd       | PLPMChar      | Read only | Contains pointer to the end of pattern string                                          |
| MatchDepth | Int32         | Read only | Contains current depth of recursion of Match function. Useful only for internal usage  |
| Level      | Int32         | Read only | Contains count of captures made. When pattern is found in input string it will be >= 1 |
| Captures   | TLPMCapture[] | Read only | Contains captures on indexes 0 to Level - 1                                            |

There are several methods which are used for pattern matching
<table>
  <tr>
    <th>Method name</th>
    <th>Parameter<th>
  </tr>
</table>

| Method name | Parameteres | Returns    | Description |
| ----------- | ----------- | ---------- | ----------- |
| Find        | SrcStr      | TLPMResult | aaaa        |
|             | PatternStr  |            |             |