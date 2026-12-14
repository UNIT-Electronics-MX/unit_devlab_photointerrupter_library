# ITR523S DDP examples

| Example | Purpose |
|---|---|
| `digital/readBlocked` | Digital use: prints `BLOCKED` / `FREE` on every change with the pulse count; send `r` to reset the counter. |
| `adc/readAnalog` | Analog use: prints the 12-bit ADC value, a percentage and the derived digital state in Serial Plotter format. |
| `i2c/i2c_scanner` | List every address that acknowledges on the bus. |

The node reads the phototransistor collector on PA2 (ADC) and derives the
digital state from the same pin with hysteresis and debounce, so both examples
read the same signal. Device ID `0x0112`, factory I2C address `0x31`.

Pins: ESP32 SDA GPIO6 / SCL GPIO7; RP2040/RP2350 `Wire1` GPIO12/13 (GPIO24/25
on Pulsar); STM32 and AVR use the board default pins.

## Address examples

| Example | Purpose |
|---|---|
| `i2c/findModule` | Find the modules on the bus and reconnect if the address changes. |
| `i2c/changeAddress` | Serial commands `scan`, `use <hex>`, `change <hex>`, `reset`, `read`, `info`. |

## Standard examples

Every DevLab library has these five (see `ARDUINO_LIBRARY_STANDARD.md`):

| Example | Purpose |
|---|---|
| `photointerrupter/basic` | The shortest useful read or action, with a connection check. |
| `i2c/findModule` | Find the module at any address and reconnect if it is unplugged. |
| `i2c/changeAddress` | Serial commands `scan`, `use <hex>`, `change <hex>`, `reset`, `read`, `info`. |
| `digital/resetPin` | Reset the module from a board pin wired to its RST pin (active LOW). Type `r` in Serial. |
| `advanced/multiPhotoInterrupter` | Several modules at once; every new module gets the next free address from `0x40`. |

Every example sets `RST_PIN` as `INPUT` in `setup()`, so the RST wire can stay
connected: Pulsar RP2350A D3 (GPIO16), other RP2040/RP2350 GPIO16, ESP32 GPIO4,
STM32 PB0, AVR D3.
