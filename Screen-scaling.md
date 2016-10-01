To handle with the variety of resolutions and screen sizes of devices, Supernova have some options to choose the better scaling mode. All project code you must declare the size of canvas:

    Supernova.setCanvasSize(1000,480)

This is the base size you must use for design your project. For 3D projects this is used only for perspective view aspect, but for 2D projects this sizes are very important to positioning objects in screen.

It`s also important know Supernova uses the origin of coordinates at bottom-left of canvas. This image represents an abstract canvas:

![Canvas](http://www.supernovaengine.org/imgs/Canvas.png)

There are 5 types of scaling mode divided by 2 categories:

## Dynamic canvas size modes

### FitWidth

This is **default** mode. This keeps canvas width but floats height. Canvas can be changed from original format, but only height changes. Should be used ```getPreferedCanvasWidth()```and ```getPreferedCanvasHeight()``` to get original canvas size.

    Supernova.setScalingMode(S_SCALING_FITWIDTH)

![Fitwidth](http://www.supernovaengine.org/imgs/Fitwidth.png)

### FitHeight

It is similar to FitWidth. This keeps canvas height but floats width. Canvas can be changed from original format, but only width changes. Should be used ```getPreferedCanvasWidth()```and ```getPreferedCanvasHeight()``` to get original canvas size.

    Supernova.setScalingMode(S_SCALING_FITHEIGHT)

![Fitheight](http://www.supernovaengine.org/imgs/Fitheight.png)

## Static canvas size modes

### Letterbox

This keeps canvas width and height but empty spaces can be show on screen.

    Supernova.setScalingMode(S_SCALING_LETTERBOX)

![Letterbox](http://www.supernovaengine.org/imgs/Letterbox.png)

### Crop

This keeps canvas width and height but part of canvas can be out of screen (not in visible area).

    Supernova.setScalingMode(S_SCALING_CROP)

![Crop](http://www.supernovaengine.org/imgs/Crop.png)

### Stretch

This keeps canvas width and height but scene objects can deform.

    Supernova.setScalingMode(S_SCALING_STRETCH)

![Stretch](http://www.supernovaengine.org/imgs/Stretch.png)