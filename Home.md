# AiCore

### Code Review:

# AiCore.py :

## Main Method:

### Initialization of Main Window: 
```python
if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = MainWindow()
    window.show()
    sys.exit(app.exec_())
```

This function is to start the main loop. `app` is to create an instance of the application. The `window` is to initialize the Main Window.

### MainWindow Class:

```python
class MainWindow(QMainWindow):
    dataUpdated = pyqtSignal(str)
```
`MainWindow` class inherits the `QMainWindow` from `PyQT library`


***

# SegmentAndMap.py :
```python
class SegmentAndMap(QWidget):
    dataUpdated = pyqtSignal(str)  
```
