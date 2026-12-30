# Hi, I'm Abhinav

I'm a Computer Engineering student at the University of Utah, graduating in 2029. I build software close to real things: sensors, bank records, music and messy contact lists.

**I'm looking for a part-time internship for spring 2027.** The best way to reach me is [LinkedIn](https://www.linkedin.com/in/abhinav-mishra123).

## Where to start

| If you're interested in | Look at | Built with |
|---|---|---|
| Full-stack or back-end work | [Finance dashboard](https://github.com/abhimishra1007/finance-dashboard) | Java, Spring Boot, PostgreSQL, React |
| Hardware and software together | [Plant watering system](https://github.com/abhimishra1007/iot-plant-watering) | C++, Python, Flask, SQLite, Raspberry Pi |
| Embedded firmware | [STM32 sensor firmware](https://github.com/abhimishra1007/stm32-bme280-firmware) | C, ARM Cortex-M4, I2C, UART |
| Desktop apps and design | [Music sequencer](https://github.com/abhimishra1007/music-sequencer) | Java, Swing, MIDI |

Each project's README has a "Start here" list with the three parts of the code most worth reading.

## Projects

### [Personal finance dashboard](https://github.com/abhimishra1007/finance-dashboard)

Upload a bank CSV and see where the money goes. It cleans up merchant names, sorts spending into categories and finds subscriptions you may have forgotten.

**The hard part:** deciding what counts as a repeating payment when dates shift and amounts change. It compares the gaps between payments and how steady the amounts are.

<a href="https://github.com/abhimishra1007/finance-dashboard"><img src="images/finance-dashboard.png" alt="Finance dashboard showing income, spending and categories from made-up data" width="640"></a>

*Sample data, made up by a script in the project.*

### [Plant watering system](https://github.com/abhimishra1007/iot-plant-watering)

A Raspberry Pi controller that reads soil moisture, runs a pump and logs everything to a web dashboard.

**The hard part:** not flooding the plant when something breaks. Each pump run has a time limit and a cooldown, so a loose sensor can't keep the water on.

<a href="https://github.com/abhimishra1007/iot-plant-watering"><img src="images/plant-dashboard.png" alt="Plant dashboard showing soil moisture and pump runs from simulated data" width="640"></a>

*Data from the built-in simulator, not a real plant.*

### [STM32 sensor firmware](https://github.com/abhimishra1007/stm32-bme280-firmware)

Reads temperature and humidity from a BME280 sensor ten times a second, with no vendor libraries. The clock, timers, I2C and UART are all set up through registers.

**The hard part:** the I2C driver. This chip needs a different sequence for reading one byte, two bytes or more, and the driver also has to recover when a sensor gets stuck.

### [Music sequencer](https://github.com/abhimishra1007/music-sequencer)

A desktop app for drawing notes on a grid and hearing them play. You can edit while the song loops.

**The hard part:** changing the music during playback without losing its place.

<a href="https://github.com/abhimishra1007/music-sequencer"><img src="images/music-sequencer.png" alt="Music sequencer with notes on a piano grid" width="640"></a>

### Outreach CRM (code not public yet)

My newest project started when an outreach email went to a professor who had already retired. The app imports contact lists, checks whether each person is still active and holds every email until a person approves it.

I directed five Claude Code agents to build it with Java, PostgreSQL and React. I set the requirements and approved the design, and a separate agent wrote the acceptance tests. Ask me for a demo.
