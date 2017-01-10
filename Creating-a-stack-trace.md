- Compile citra using the Building for Windows guide. You need to have access to the source code (this is very important).
- In Microsoft Visual Studio, select `File` -> `Open` -> `Project/Solution` and open `citra-qt.exe` in `/citra/build/bin/Release`.
- Select `Debug` then `Start Debugging` or press F5 to start the debugging process.
- Run the game and initiate the crash.
- A message box will pop open saying `citra-qt.exe has triggered a breakpoint`, select `Break`.
![](http://i.imgur.com/GrGViVu.png)
- If the Call Stack isn't showing, select `Debug` -> `Windows` -> `Call Stack`.
- Copy or screenshot the content of the Call Stack window.