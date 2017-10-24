## How to start

```python
class firststep(QDialog): #inherit from QDialog
  def __init__(self): 
    QDialog.__init__(self) # constructor methods for base class which is QDialog

```

## Get the layout

```python
    layout =QVBoxLayout() # vertical and horizontal and grid layout possible 
    layout = QHBoxLayout()
```

## Add widgets and put them on the layout

```python
# create widgets
label = QLabel("Hi Hello")
button = QPushButton("OK")

# place them on the layout
layout.addWidget(label)
layout.addWidget(button)

# instruct the application instance to use this layout

self.setLayout(layout)
```