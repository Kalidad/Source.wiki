Messenger Setting



;
; AutoHotkey Version: 1.x
; Language:       English
; Platform:       Win9x/NT
; Author:         A.N.Other <myemail@nowhere.com>
;
; Script Function:
;	Template script (you can customize this template by editing "ShellNew\Template.ahk" in your Windows folder)
;
IniRead, Directory, Settings, Directory, Location
Gui,+AlwaysOnTop +ToolWindow
Gui,Add,Picture,x-1 y-2 w300 h285 0x4000000,%Directory%\Data\img\background\blue_overlay.jpg
Gui,Add,Text,x8 y4 w100 h13 BackgroundTrans E0x20 c0xFFFFFF,Text Color
Gui,Add,Text,x10 y52 w100 h13 BackgroundTrans E0x20 c0xFFFFFF,Room Channel
Gui,Add,Text,x10 y102 w100 h13 BackgroundTrans E0x20 c0xFFFFFF,Text Size
Gui,Add,DropDownList,x7 y21 w120 vTextColor,Black||Red|Green|Blue|White|Brown|
Gui,Add,DropDownList,x7 y121 w120 vChannel,Barren Crossings||Wailing Caverns|A.S.L|401kLess|ICQ|Kazaa|The Land Before Time|Reptar|Mitch Hedburg
Gui,Add,DropDownList,x7 y70 w120 vTextSize,Large||Normal|Small

Gui,Add,Picture,x299 y0 w53 h53,C:\Users\PRESS TO ENTER\Desktop\2015 Work\Data\img\Pressed1.png
Gui,Add,Checkbox,x285 y40 w12 h12 vFlareOrb,
Gui,Add,Picture,x299 y54 w53 h53,C:\Users\PRESS TO ENTER\Desktop\2015 Work\Data\img\Pressed2.png
Gui,Add,Checkbox,x285 y94 w12 h12 vWin8,
Gui,Add,Button,x6 y151 w43 h23 Default 0x1,Apply
Gui,Add,Text,x149 y5 w100 h13 BackgroundTrans E0x20 c0xFFFFFF,Select a start button
Gui,Show,x706 y261 w351 h194 , Settings
Menu, Tray, Icon,%directory%\data\img\Tools.ico

Return
GuiClose:
ExitApp
Return

ButtonApply:
Gui, Submit , Nohide
if Flareorb!=0
Icon=Pressed1.png
if Win8!=0
Icon=Pressed2.PNG
IniWrite, %Color%, %directory%\Settings, Toolbar, Color
IniWrite, %Icon%, %directory%\Settings, Toolbar, StartButton
IniWrite, %Clockpos%, %directory%\Settings, Toolbar, ClockPosition
IniWrite, %Theme%, %directory%\Settings, Toolbar, Theme
Send ^-
return


