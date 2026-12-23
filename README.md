# BLE Distance Calculator

Estimates how far away a Bluetooth Low Energy device is from the strength of its signal.

**[Try it](https://ble-distance-calculator.vercel.app)**

## How it works

```
d = 10 ^ ((P - S) / (10 × N))
```

| | Meaning | Example |
| --- | --- | --- |
| `d` | Estimated distance in metres | 6.31 |
| `P` | Signal strength one metre from the device, in dBm | -59 |
| `S` | Signal strength you measure now (RSSI), in dBm | -75 |
| `N` | How much the surroundings weaken the signal, usually 2 to 4 | 2 |

Treat the result as a rough guide. Walls, people and the way a phone is held all change the signal.

## Run it

Everything is in one file with no dependencies. Download [index.html](index.html) and open it in a browser.
