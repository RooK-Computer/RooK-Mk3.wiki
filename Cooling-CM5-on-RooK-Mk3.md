The Mk3 board whas designed with the CM4 in mind but is forward-compatible to the CM5. Running one on RooK provides a huge performance boost and allows playing more demanding games. However the CM5 is running hotter than the CM4 and a passive cooling solution simply doesn't cut it.

Unfortunately, there is no fan connector on the Mk3 board. So temperature-controlling the fan is not an option. But running a fan as full speed is! If you want to mod your Mk3 board and don't hesitate to solder a bit, please keep reading.

## Where to connect

There are a few test points on the board which can be used to provide power to the fan.

* TP2 is connected to +5V
* TP4 is connected to GND - if a cartridge is put in
* TP5 is connected to GND as soon as power is provided to the board.

For running a fan in a RooK at home we recommend using TP2 and TP4. For a RooK in a tournament or otherweise 24/7 operation setting, we recommend using TP2 and TP5, as the fan keeps running while cartridges are swapped. Of course even in tournament settings a FAN connected to TP2 and TP4 will do the job.

## What to connect

If you got ahold of a CM5 active cooler like [this one](https://www.amazon.de/CM5-FAN-3007-B-5V-Raspberry-Adjustable-Efficient-Included/dp/B0DRVJ6QF5) or [this one](https://www.amazon.de/All-Cooling-Raspberry-Compute-Module/dp/B0DXKZ4D76), it already has the correct connector to be used. We recommend getting corresponding cables. Keeping the connector in place enables removing the cooler in the future.
For our testing we used [this](https://www.amazon.de/dp/B0BNCHC5Q4) pack of connectors with cables attached.

## how to connect

According to the [Raspberry PI Documentation](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#raspberry-pi-5-fans) the pinout of the connector is as follows:

* RED, Pin 1, +5V
* BLUE, Pin 2, PWM Signal
* BLACK, Pin 3, GND
* YELLOW, Pin 4, Fan Speed Signal

We're only interested in two of those lines: Pin 1 and Pin 3, or RED and BLACK. However the cables we used for testing have different colours. To ensure that you get the right wires, connect the cable to the fan and check which colour on one side of the connection is connected to which connection, see this photo:
![B1D27585-282B-4C9B-8496-6C42A428923A_4_5005_c](https://github.com/user-attachments/assets/17298e81-91dd-434c-a3df-b4ede9392b82)

As you can see on the photo, the RED wire is connected to the white one, while the BLACK one is connected to red.
With this information, to a soldering plan, like this:

* White (=RED, +5V) needs to be soldered to TP2
* Red (=BLACK, GND) needs to be soldered to TP4

Beware as this is an example soldering plan: if you plan to keep the fan running while RooK is off, you would have to switch TP4 for TP5. The colours of your wires may be different as well.

## Caveats

As you're going to have a "free-roaming" cable inside of RooK, you have to prevent it from interfering with the cartridge slot. Use some tape to fix it to one of the walls away from the cartridge slot.

## Profit!

Once you executed the soldering plan, you can install your CM5 and cool it while gaming. Congratulations!