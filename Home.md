Welcome to the kohlenstoffdioxid wiki!

# Constraints
* LiPo battery as power supply
* Small enough to be portable
* Low cost

# Setup
* Sensor reads CO2 
* Huzzah reads value and:
  * pushes value to display
  * if value > configured threshold: activate alarm
  * if WiFi available: pushes value to remote Influx database

# Interfaces
* I2C_1: CO₂ sensor, pins: SDA, SCL
* I2C_2: temperature & humidity sensor, pins: SDA, SCL
* UART: e-ink display, pins: TX, RX
* D2: vibration motor, GPIO pins: #2 & #16