### Here is an example...
```python
from custom import CTT, Y, isDark # Load "CTT" class (You also can load X, TOP... from custom.py)
from tkinter.ttk import Entry # From tkinter.ttk import Entry
from sv_ttk import set_theme # Optional, You can use sun-valley-ttk theme

example = CTT()
example.title("CTT example") # Optional
example.geometry(980, 560) # Optional
# example.iconbitmap(...) # Optional
entry = Entry(example.titlebar, width = 30) # You can also replace with other widget
entry.pack(pady = 2, padx = 2, fill = Y) # You can also change a way to pack like : grid?
if isDark: set_theme("dark")
else: set_theme("light")
example.mainloop()
```
#### View:
![image](https://user-images.githubusercontent.com/71159641/212782066-165eb76a-0d7b-468a-9711-64205d2d912c.png)
![image](https://user-images.githubusercontent.com/71159641/212782071-e9f27753-ed57-4902-893f-058bc3e40d2b.png)
