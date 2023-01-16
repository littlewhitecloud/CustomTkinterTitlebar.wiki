### Include 
> - tkinter 
> - os
> - ctypes
> - pillow
> - darkdetect
> - blurwindow
> - mw _*Special dll module load with ctypes.windll*_
```python
from tkinter import Tk, Button, Menu, Frame, Label, X, Y, TOP, RIGHT, LEFT, FLAT
from os import getcwd
from ctypes import windll
try:
	from PIL import Image, ImageTk
	from darkdetect import isDark
	from BlurWindow.blurWindow import blur
except:
	from os import system
	system(".\build.bat")
	from PIL import Image, ImageTk
	from darkdetect import isDark
	from BlurWindow.blurWindow import blur
try:
	mw = windll.LoadLibrary(".\mw64.dll")
except OSError: # Use 32 bit
	mw = windll.LoadLibrary(".\mw32.dll")
```

### Document
#### applywindow
##### Apply effect on the target window
Require : window
```python
def applywindow(window):
	""" Apply effect on the target window """
	window.overrideredirect(True)
	mw.gethwnd()
	mw.setwindow()
	window.withdraw()
	window.deiconify()
```

#### CTT
##### A class for custom titlebar window
### Including in CTT
### init
##### Class initialiser
Require : theme : str ("followsystem", "light", "dark")
```
--snip--
```
Usage:
```python
example = CTT(theme = "dark")
exmaple.mainloop()
```

### title
##### Rebuild tkinter's title
Require : text : str (any)
```python
def title(self, text):
	""" Rebuild tkinter's title """
	self._titletext["text"] = text # Will find a good way to show ... if text is too long
	self.wm_title(text)	
```
Usage:
```
# target
target.title("Test")
```

### title_grey
#### ...
```python
def title_grey(self):
	""" ... """
	self._titletext["foreground"] = "grey"
```

### title_back
#### ...
```python
def title_back(self):
	""" ... """
	self._titletext["foreground"] = "white"
```