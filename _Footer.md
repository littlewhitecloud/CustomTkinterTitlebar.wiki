A little annotation
```
	CustomTkinterTitlebar
	Information {
		< A project can help you have custom tkinter titlebar easily >
		Contributors {
			Author : Littlewhitecloud
			Contributor : sadjok (My another account on my another account)
		}
		Require {
			Windows >= 10
			Python >= 3.8.0
			Tkinter >= 8.6
			Pillow >= 9.0.0
		}
		Information {
			https://www.github.com/littlewhitecloud/customtkintertitlebar/README.md
			https://www.bilibili.com/read/cv20558473
		}
		View {
			Waiting for add images
		}
	}
	Custom.py
	Functions {
		Main {
			Tk
		}
		Other {
			ACCENTPOLICY
			INDOWCOMPOSITIONATTRIBDATA
			HEXtoRGBAint
			blur
			theme
			isDark
		}
		About {
			class Tk(tkinter.Tk)
			< Rebuild Tk Window >
			Args:
				tkinter.Tk : class
			functions {
				disabledo(self)
					< For disable button get event's command >
				useicon(self, flag)
					< Show icon >
					flag : bool
				usetitle(self, flag)
					< Show title text >
				usemaxmin(self, minsize, maxsize, minshow, maxshow)
					< Show / Disable min or max button >
					minsize : bool
					maxsize : bool
					minshow : bool
					maxshow : bool
				addblur(self)
					< Add blur effect to window >
				popupmenu(self, event)
					< Popup menu >
					event : anything
				dragging(self, event)
					<Start drag window>
					event : anything
				stopping(self, event)
					< Window stop >
					event : anything
				moving(self, event)
					< Window moving >
					event : anything
				focusout(self, event)
					< When focusout >
					event : anything
				focusin(self, event)
					< When focusin >
					event : anything
				resize(self)
					< Resize window >
				maxsize(self, event)
					< Maxsize Window >
					event : anything
				minsize(self)
					< Minsize window >
				...
				Rebuild {
					title(self, text)
					iconbitmap(self, photo)
					geometry(self, size)
				}
			cut from windowblur
			class ACCENTPOLICY(ctypes.Structure)
			class INDOWCOMPOSITIONATTRIBDATA(ctypes.Structure)
			HEXtoRGBAint(HEX)
				HEX : string
			blur(hwnd, hexColor = False, Acrylic = False, Dark = False, AccentState = 3)
				hwnd : int
				hexColor : bool
				Acrylic : bool
				Dark : bool
				AccentState : int
			cut from darkdetect
			theme
				< Get current theme >
				nothing require
			isDark
				< Check if theme is dark >
				nothing require
			}
		}
	}
```