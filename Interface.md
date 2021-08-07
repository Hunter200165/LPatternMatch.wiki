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
		<th rowspan="2">Method name</th>
		<th colspan="3">Parameter</th>
		<th rowspan="2">Return type</th>
		<th rowspan="2">Description</th>
	</tr>
	<tr>
		<th>Parameter name</th>
		<th>Parameter type</th>
		<th>Parameter description</th>
	</tr>
	<tr>
		<th rowspan="6">Find</th>
		<th align="left">SourceStr</th>
		<th align="left">PLPMChar</th>
		<th align="left">Pointer to first char in source string</th>
		<th rowspan="6">TLPMResult</th>
		<th rowspan="6" align="left">
			Tries to find specified pattern in the input string.<br/><br/>
			If pattern is found, then Res will be pointer to the char in source string where pattern starts (basically it is Captures[0].Init)<br/>
			If pattern is not found then Res will be nil.<br/><br/>
			Also - if pattern string contains no special characters (that will actually turn it into pattern) - simple substring position calculation function will be used instead of pattern matching.<br/><br/>
			Returns status of execution: 0 if there were no errors during execution and error code if something wrong was done.
		</th>
	</tr>
	<tr>
		<th align="left">PatternStr</th>
		<th align="left">PLPMChar</th>
		<th align="left">Pointer to first char in pattern string</th>
	</tr>
	<tr>
		<th align="left">SourceStrLength</th>
		<th align="left">Int32</th>
		<th align="left">Length of source string in chars (not in bytes)</th>
	</tr>
	<tr>
		<th align="left">PatternStrLength</th>
		<th align="left">Int32</th>
		<th align="left">Length of pattern string in chars (not in bytes)</th>
	</tr>
	<tr>
		<th align="left">PosToStart</th>
		<th align="left">Int32</th>
		<th align="left">Position to start from; 0-based</th>
	</tr>
	<tr>
		<th align="left">out Res</th>
		<th align="left">PLPMChar</th>
		<th align="left">Output pointer to the first char of pattern match or nil, if nothing was found</th>
	</tr>
	<tr>
		<th rowspan="3">Find</th>
		<th align="left">SourceStr</th>
		<th align="left">TLPMString</th>
		<th align="left">Source string</th>
		<th rowspan="3">TLPMResult</th>
		<th rowspan="3" align="left">
			Tries to find specified pattern in the input string.<br/><br/>
			This is proxy method, that will call original Find method under the hood, therefore all parameters mean exactly the same; Returns the same as original Find method does.<br/><br/>
			If there are captures - this method will fix their positions to be 1-based instead of 0-based, as they are by default.
		</th>
	</tr>
	<tr>
		<th align="left">PatternStr</th>
		<th align="left">TLPMString</th>
		<th align="left">Pattern string</th>
	</tr>
	<tr>
		<th align="left">PosToStart</th>
		<th align="left">Int32</th>
		<th align="left">Position to start from; 1-based</th>
	</tr>
	<tr>
		<th>GetCaptureContent</th>
		<th align="left">Index</th>
		<th align="left">Int32</th>
		<th align="left">Specifies index of capture to get content from</th>
		<th>TLPMString</th>
		<th align="left">
			Converts content from specified capture to string.<br/><br/>
			If invalid index is passed - will return empty string.
		</th>
	</tr>
</table>