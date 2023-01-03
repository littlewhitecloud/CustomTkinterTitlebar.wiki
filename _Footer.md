### Here is an example...
```
from custom import CTT # Load "CTT" class
from tkinter.ttk import Entry

example = CTT()
example.title("CTT example")
# example.geometry(...)
# example.iconbitmap(...)
entry = Entry(example.titlebar) # Set master "CTT"'s <titlebar>
#entry.pack(...)
entry(pady = 1, padx = 1, fill = X)
example.mainloop()
```