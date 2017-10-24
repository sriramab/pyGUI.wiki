```python
from PyQt5.QtCore import *
from PyQt5.QtGui import *
import sys
```


with ending

```python
app = QApplication(sys.argv) # create a new instance of Qapplication, only one per program is permitted
dialog = QDialog() 
dialog.show # show the dialog
app.exec_() # execute the application

```