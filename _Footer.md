### Here is an example...
```python
from custom import CTT, Y # Load "CTT" class (You also can load X, Y... from custom.py)
from tkinter.ttk import Entry

example = CTT()
example.title("CTT example")
example.geometry(980, 560)
# example.iconbitmap(...)
entry = Entry(example.titlebar, width = 30) # Set master "CTT"'s <titlebar>
#entry.pack(...)
entry.pack(pady = 2, padx = 2, fill = Y)
example.mainloop()

```
#### View:
![image](https://user-images.githubusercontent.com/71159641/210322483-febe0774-93af-4d41-9514-2dd1ba082c93.png)
