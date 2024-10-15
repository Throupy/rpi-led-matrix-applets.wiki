Learn how to create and configure individual applets.

## Applet Definition
The custom applet class **must** inherit from the base `Applet` class, which can be imported from `applets.base_applet`, for example:
```python
from applets.base_applet import Applet

class MyAwesomeApplet(Applet):
    def __init__(self, *args, **kwargs):
        super().__init__("My Awesome Applet", *args, **kwargs)
```

### MatrixDisplay
Each applet has a reference to the `MatrixDisplay` class. Put simply, this class controls writing and interacting with the LED matrix. Also, the `DisplayMatrix` class contains functionality for loading new fonts. **Existing applets are tested with 5x5 fonts, you can load in larger fonts, however you may have to add additional wrapping / shortening methods for your applets**. Other useful MatrixDisplay attributes include:

```python
class MatrixDisplay()
...
    # self.matrix is the reference to the actual RGBMatrix from hzeller's library. This is where you can find native attributes e.g. matrix.width,  matrix.height, matrix.options, etc.
    self.matrix
    # max chars per line indicates the max chars per line (who would have guessed) based on the current in-use font.
    self.max_chars_per_line
    # offscreen canvas is the canvas to which the MatrixDisplay class actually writes to
    self.offscreen_canvas
```

There are also some 'template' methods within the class which are used for writing to the screen. For example, `MatrixDisplay.draw_centered_text()`, or `MatrixDisplay.draw_progress_bar`. These methods are still under development and may not perform perfectly.

Finally, there are some helper functions such as `MatrixDisplay.show_message()`, which can show an error / informational message based on the supplied parameters. There is also `MatrixDisplay.get_text_width()` which gets the width of a section of text. 

### Resources Directory

The `BaseApplet` (parent) class creates a reference to a resources directory within the applet's directory. The loading of this directory is handled by the menu system, thus this directory is accessible through `self.resource_directory`, which will return the full filesystem path.

```python
class MyAwesomeApplet(Applet):
    def __init__(self, *args, **kwargs):
        super().init("Applet Name", *args, **kwargs)

    def display_image(self):
        image_path = os.path.join(self.resources_directory, "image.png")
        ...
```

## Applet Configuration
Each applet has its own `config.json` file located in its directory. This file contains metadata and specific options for the applet.

### Required Configuration Options
This file is required in order to load the applet into the menu system. Below is an exmaple definition of a `config.json` file. All of the configuration options below are required in order for the applet to build successfully within the application.

Note: The `class_name` configuration parameter **must** match the name of the class within `main.py`.

```json
{
    "name": "Template Applet",
    "description": "Stuff",
    "version": "1.0",
    "author": "Joe Bloggs",
    "class_name": "TemplateApplet"
}
```

### Optional Configuration Options

Similar to the resources directory, every `Applet` has access to an `options` attribute. This attribute is a dictionary containing key-value pairs of custom configuration parameters for the applet. These configuration parameters are defined in the `config.json` file for each applet.

These options can be loaded within the `__init__` function of the applet, and then accessed accordingly. Below is a basic example of this.
```python
class MyAwesomeApplet(Applet):
    def __init__(self, *args, **kwargs):
        super().init("Applet Name", *args, **kwargs)
        self.option_value = self.options.get("example_option")
```
Note: This would require the `config.json` to look like:
```python
{
    "name": "Template Applet",
    "description": "Some amazing stuff!",
    "version": "1.0",
    "author": "Joe Bloggs",
    "class_name": "TemplateApplet",
    "options": {
        "example_option": "example_value"
    }
}
```

## Starting Applets and The Main Loop
All `Applet` implementations should implement the `start` method. Inside this method, you should add a while loop which will run the app until an interrupt is received from an input handler (e.g. CTRL+C or the 'B' button on an XBOX controller). An example is shown below.

```python
def start():
    """Start the applet"""
    self.log("Starting applet")
    while not self.input_handler.exit_requested:
        self.display.clear() # clear the display
        # here, you can do things with the display - set images, text, etc.
        self.display.offscreen_canvas = self.display.matrix.SwapOnVSync(self.display.offscreen_canvas) # required
        time.sleep(1) # you may wish to change the delay
```

This `start` method can call other methods from within the applet to, for example, fetch data from an API. An example of this can be found below.

```python
@staticmethod
def fetch_data():
    """Fetch data from a cool API and return it for the mainloop"""
    data = requests.get("http://api.com/get_data")
    ...
    return data

def start():
    """Start the applet"""
    self.log("Starting applet")
    while self.input_handler.exit_requested:
        self.display.clear() # clear the display
        # fetch data from API
        text = self.fetch_data()
        # write the data to the matrix
        self.display.draw_text(
            18, # x
            32, # y
            text,
            graphics.Color(200, 200, 200) # white
        )
        self.display.offscreen_canvas = self.display.matrix.SwapOnVSync(self.display.offscreen_canvas)
        time.sleep(1) # you may wish to change the delay
```

## Over to you!
You can get started created your own applet by copying the `template_applet` directory, renaming it, and getting started with modifying the `config.json` and `main.py` files. Happy coding!