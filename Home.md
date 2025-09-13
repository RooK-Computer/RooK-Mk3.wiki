Welcome to the RooK-Mk3 wiki!

Here you will find everything you need to know to get your RooK-Mk3 going. 

## USB

To get USB working, you need the following snippet in your config.txt in a way that it is applied (i.e. under the section [all]):

```
dtoverlay=dwc2,dr_mode=host
```

## Sound

To enable the audio jack, you need to add another line to your config.txt:

```
dtoverlay=audremap
```

## Physical buttons

RooK has three physical buttons: Quit game, reset game and shutdown console. Those three Buttons are connected to GPIO Pins of the Compute Module and will drive the GPIO pin LOW upon pressing the button. The mapping is as follows:

* Quit game: GPIO6
* Reset game: GPIO4
* Shutdown console: GPIO5

When reading those buttons, you need to enable the internal pullup resistors on those GPIO pins.