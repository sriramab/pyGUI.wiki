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

## EVENTS add user interaction to the Dialog application

```python
# event means a verb: moving a mouse, clicking button, a keyboard click
# capture-event (handle, take action, event listener)
# link event to nothing, system function, user function ---> def function:
# python_events: textchange, clicked and many for as many widgets

```

### link event to a handler, we need to connect them

```python
button.clicked.connect(self.close) 
#here connect is used to link button and code

```

### link to our function

```python
button.clicked.connect(self.close)
# or
button.clicked.connect(self.mydef)

def mydef(self, text):
  self.label.setText(text)
```

## Customise layout

* QVBoxLayout() - n rows, 1 column
* QHBoxLayout() - 1 row, n columns
* QGridLayout() - n row, m columns
* QFormLayout() - n rows, 2 column

```python
# Grid layout works as a matrix (row, column) indices. _indices_ start from 0
```