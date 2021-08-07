# Example usage of LPM

```pas

uses
    HPatternMatch.Core;

var LPM: TLPMMatchState;
    A, B: UnicodeString;
    Res: TLPMResult;
    i: Integer;
begin 
    { Define A and B, Source string and pattern string }
    A := 'hello world, hell no, hello my peaceful world';
    B := '(hello.-)%p.-(hello.+)';
    { Find string (or don't) }
    Res := LPM.Find(A, B, 1);
    { Check if there was an error 
        Basically it is the same as: if not (Res = 0) then
    }
    if LongBool(Res) then 
        WriteLn('There was an error matching string : ', Res)
    { Check if there is a match }
    else if LPM.Level = 0 then 
        WriteLn('No match found')
    else 
        for i := 0 to LPM.Level - 1 do begin 
            { Do whatever you want with results of matching. It is *that* simple }
            WriteLn('Capture[', i, ']: Pos = ', LPM.Capture[i].Position, '; Length = ', LPM.Capture[i].Length, '; Content = ', LPM.GetCaptureContent(i));
        end;
    { No need to free the instance, as it is record type }
end.
```