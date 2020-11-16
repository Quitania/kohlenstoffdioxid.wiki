This page gives a quick overview of the different CO₂ sensors that were evaluated.

# BME680
* metal oxide, detects VOCs by adsorption (and subsequent oxidation/reduction)
* Outputs temperature, humidity, pressure and indoor-air-quality
* automated calibration process
  * 5 min in LP mode
  * 20 min in ULP mode
* baseline is stored on chip
* power consumption:
  * low power mode: 0.9mA
  * ultra-low power mode: 0.09mA
* 10yr lifespan
* I2C or SPI interface
* 18€

# SGP30
* metal oxide, measuring H2 and Ethanol
* Outputs TVOC and CO₂eq 
* dynamic baseline compensation algorithm
* calibration
  * initial baseline: 12 hrs
  * For normal operation: exposing the sensor to outside air for 10min cumulative time should be sufficient
* extra humidity sensor can be used for humidity compensation
* requires additional EEPROM for storing baseline
* 48mA
* 10yr lifespan
* I2C interface
* 16€

# SCD30
* infrared, measures CO₂
* Outputs CO₂, temperature and humidity
* automated calibration process
  * for initial baseline: 7 days, in which the sensor needs to be exposed to fresh air for at least 1 hour
  * For normal operation: fresh air for one hour every day
* included temperature sensor can be used for temperature compensation
* extra altitude sensor can be used for altitude compensation
* baseline is stored on chip
* 19mA
* 15yr lifespan
* I2C or UART interface
* 50€