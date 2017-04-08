## Special Key Binds  
### [Binds explained](https://github.com/Derpduck/Gang-Garrison-2/wiki/Binds)  
  
Binds can now be made for non-character keys, e.g. Shift, Space, Tab, etc.  
  
However this system is not ideal, currently the easiest solution is using the numbers assigned to each key internally within Game Maker to assign it to a bind.  
This will mean referencing the table found on this page for each key.  
  
Prefix the number with a `$` character to bind the key.
Bind and unbind these keys in the same way as normal keys with:  
`bind KEYCODE COMMAND`  
`unbind KEYCODE`  

### Example:  
`bind $45 "say Hello!"`  
Will bind `Insert` to `say Hello!`.  
  
This page can be opened in-game by entering `binds list` into console.  

***

Key | Number
--- | ---
Backspace | 8
Tab | 9
Enter | 13
Shift | 16
Control | 17
Alt | 18
Pause | 19
Escape | 27
Space | 32
Page Up | 33
Page Down | 34
End | 35
Home | 36
Left Arrow | 37
Up Arrow | 38
Right Arrow | 39
Down Arrow | 40
Print Screen | 44
Insert | 45
Delete | 46
Numpad 0 | 96
Numpad 1 | 97
Numpad 2 | 98
Numpad 3 | 99
Numpad 4 | 100
Numpad 5 | 101
Numpad 6 | 102
Numpad 7 | 103
Numpad 8 | 104
Numpad 9 | 105
Numpad Multiply | 106
Numpad Add | 107
Numpad Subtract | 109
Numpad Decimal | 110
Numpad Divide | 111
F1 | 112
F2 | 113
F3 | 114
F4 | 115
F5 | 116
F6 | 117
F7 | 118
F8 | 119
F9 | 120
F10 | 121
F11 | 122
F12 | 123
Left Shift | 160
Right Shift | 161
Left Control | 162
Right Control | 163
Left Alt | 164
Right Alt | 165