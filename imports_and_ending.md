```python
from PyQt5.QtCore import *
from PyQt5.QtGui import *
import sys
```


with ending

```python
app = QApplication(sys.argv) # create a new instance of Qapplication, only one per program is permitted
dialog = QDialog() # assign a dialog to application
dialog.show # show the dialog
app.exec_() # execute the application
# other form of the above line
# with this new syntax will exit with a specific code like
# sys.exit(app.exec_()) # same results but with specific exit code.

```