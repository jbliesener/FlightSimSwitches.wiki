Install the "FlightSimSwitches" library through the Arduino Library manager and include it in your sketch.
That should automatically include a

```
#include <FlightSimSwitches.h>
```

in your code.

### Instantiating the `FlightSimSwitches` object

Your code needs to define at least one `FlightSimObjects` object. There are two
ways to do this. You can either provide all parameters on the declaration of
the object or specify them one by one in the `setup()` function.

To specify all details on declaration of the `FlightSimSwitches` object, use
this template:

```
const uint8_t  INPUT_PINS[] = {2, 5, 6, 7};   // Put the pin numbers of your input pins here
const uint8_t  ROW_COUNT = 1;                 // Only used for switch matrix. Leave 1 for
                                              // switches directly connected to input pins
const uint8_t  OUTPUT_PINS[] = {};            // Output pins for switch matrix. Leave empty for
                                              // switches directly connected to input pins
const bool     ACTIVE_LOW = true;             // Do the switches connect to GND (true) or to VCC (false)
const uint32_t SCAN_RATE = DEFAULT_SCAN_RATE; // How fast should the switches be scanned? Default scan
                                              // rate is every 15 ms.
const uint8_t  INPUT_COUNT = sizeof(INPUT_PINS) / sizeof(INPUT_PINS[0]);

FlightSimSwitches switches(ROW_COUNT,         // number of rows
                           OUTPUT_PINS,       // pins for row selection
                           INPUT_COUNT,       // number of input pins
                           INPUT_PINS,        // column pins
                           SCAN_RATE,         // scan speed
                           ACTIVE_LOW);
```
Alternatively, it is possible to declare a FlightSimSwitches object without any
parameters and define those in the `setup()` function:

```
FlightSimSwitches switches;

void setup() {
  switches.setNumberOfInputs(4);
  switches.setInputPins(SWITCH_PINS(2, 5, 6, 7));  // Set your input pin numbers here

  ...
}
```

### Starting the switches

You **must** call `FlightSimSwitches.begin()` in your `setup()` function. This
will check the configuration of the object and configure input and output pins
accordingly.
**There is no need to call `pinMode()` for any of the pins, the library does this
automatically**

Choose and include the switch types according to the aircraft you use. See the other
Wiki pages for additional information