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
CTT.title("Test")
```

### usetitle
#### Show / forget titlename
Require : flag : bool (True, False)
```python
def usetitle(self, flag = True):
	""" Show / forget titlename """
	if not flag:
		self._titletext.pack_forget()	
```
Usage:
```
CTT.usetitle(False)
```

### titlenameconfig
#### Config the titlename
Require pack : str ("left", "right", "bottom") font : tuple (fontname : str, fontsize : int, fonttype : str)
```python
def titlenameconfig(self, pack = "left", font = None):
	""" Config the titlename """
	self.usetitle(False)
	if pack == "left":
		self._titletext.pack(side = LEFT)
	elif pack == "right":
		self._titletext.pack(side = RIGHT)
	else:
		self._titletext.config(justify = "center")
		self._titletext.pack(expand = True)
	if font:
		self._titletext.config(font = font)
```
Usage:
```python
CTT.titlenameconfig("bottom", font = ("Consolas", 11, "italic"))
```

### useicon
#### Show / forget icon
Require : flag : bool (True, False)
```python
def useicon(self, flag = True):
	""" Show / forget icon """
	if not flag:
		self._titleicon.pack_forget()
```
Usage:
```python
CTT.useicon(False)
```

### iconphoto
#### Rebuild tkinter's iconphoto
Require : image : any : str (any)
```python
def iconphoto(self, image):
	""" Rebuild tkinter's iconphoto """
	self._icon = Image.open(image)
	self._icon = self._icon.resize((16, 16))
	self._img = ImageTk.PhotoImage(self._icon)
	self._titleicon["image"] = self. _img
	self.wm_iconphoto(self._img)
```
Usage:
```python
CTT.iconphoto("tk.png")
```

### iconbitmap
#### Rebuild tkinter's iconbitmap
Require : image : str (any)
```python
def iconbitmap(self, image):
	""" Rebuild tkinter's iconbitmap """
	self._icon = Image.open(image)
	self._icon = self._icon.resize((16, 16))
	self._img = ImageTk.PhotoImage(self._icon)
	self._titleicon["image"] = self. _img
	self.wm_iconbitmap(image)
```
Usage:
```python
CTT.iconbitmap("tk.ico")
```

### usemaxmin
#### Show / Disable min / max / button
Require : minsize : bool (True, False), maxsize : bool (True, False), minshow : bool (True, False), maxshow : bool (True, False)
```python
def usemaxmin(self, minsize = True, maxsize = True, minshow = True, maxshow = True):
	""" Show / Disable min / max button """
	if not minshow:
		self._titlemin.pack_forget()
	elif not minsize:
		self.min_on_enter(None)
		self._titlemin["command"] = self.disabledo
		self._titlemin.unbind("<Leave>")
		self._titlemin.unbind("<Enter>")
	if not maxshow:
		self._titlemax.pack_forget()
	elif not maxsize:
		self.max_on_enter(None)
		self._titlemax["command"] = self.disabledo
		self._titlemax.unbind("<Leave>")
		self._titlemax.unbind("<Enter>")
```
Usage:
```python
CTT.usemaxmin(False, False, True, False)
```
