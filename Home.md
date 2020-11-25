Welcome to the kohlenstoffdioxid wiki!

# Constraints
* LiPo battery as power supply
* Small enough to be portable
* Low cost

# Setup
* Microcontroller reads sensor data values and:
  * pushes value to display
  * if value > configured threshold: activate alarm
  * if WiFi available: pushes value to remote Influx database

# Values
* all values from CO₂ sensor
* any baseline(s)
* Humidity
* Temperature

# Interfaces
* I2C_1: CO₂ sensor, pins: SDA, SCL
* I2C_2: temperature & humidity sensor, pins: SDA, SCL
* I2C_3: real time clock, pins: SDA, SCL
* D2: NeoPixel Ring, GPIO pins: #2 & #16
* D4: vibration motor, GPIO pins: #0 & #15