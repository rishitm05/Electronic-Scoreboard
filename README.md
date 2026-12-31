# Electronic Cricket Scoreboard

An electronic scoreboard that tracks runs and wickets, taken from breadboard to PCB design.

![The scoreboard on a breadboard](Pictures/image27.jpg)

**[Full report (PDF)](Report.pdf)** | **[Portfolio](https://rishitm05.github.io/#earlier-projects)**

## How it works

- 555 timer circuits (astable and monostable) create the pulses that change the score
- Cascaded 4026 counters drive five 7-segment displays
- LEDs switch on when the light level drops below about 425 lux

## PCB design

I converted the CircuitWizard schematic to Fusion 360 and designed a PCB.

![PCB design](Pictures/image28.png)

**Tools:** CircuitWizard, Fusion 360
