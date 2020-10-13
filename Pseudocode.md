# Prototype
* write data to database
* write baseline to EEPROM

code:

    setup() {
      initialize wifi
      read baseline from memory
      check if baseline is valid?
        yes {
          set baseline with read value
          switch to normal operation mode
        }
        no {
          switch to finding baseline operation mode
        }
      }
    }

    loop() {
      count running time
      check operational mode?
        normal {
          check if running time is one hour?
            yes {
              read current baseline
              save baseline to memory
              check if wifi is available?
                yes {
                  send baseline to influx db
                }
              }
            }
          }
        }
        finding baseline {
          check if running time is twelve hours?
            yes {
              read current baseline
              save baseline to memory
              check if wifi is available?
                yes {
                  send baseline to influx db
                }
              }
              switch to normal operation mode
            }
          }
        }
      }
      read sensor data
      check if wifi is available?
        yes {
          send sensor data to influx db
        }
      }
      sleep(10)
    }

# Full program
* write data to database
* write baseline to EEPROM
* check date of baseline
* correct for humidity
* trigger alarm
* output data to screen

code:

    setup() {
      initialize wifi
      read baseline from memory
      check date of baseline is older than 7 days?
        no {
          set baseline with read value
          switch to normal operation mode
        }
        yes {
          switch to finding baseline operation mode
        }
      }
    }

    loop() {
      count running time
      check operational mode?
        normal {
          check if running time is one hour?
            yes {
              read current baseline
              save baseline to memory
              check if wifi is available?
                yes {
                  send baseline to influx db
                }
              }
            }
          }
        }
        finding baseline {
          check if running time is twelve hours?
            yes {
              read current baseline
              save baseline to memory
              check if wifi is available?
                yes {
                  send baseline to influx db
                }
              }
              switch to normal operation mode
            }
          }
        }
      }
      read sensor data
      calculate absolute humidity
      check if difference between old absolute humidity and new absolute humidity > threshold
        yes {
          set absolute humidity
        }
      }
      check if sensor data is > threshold
        yes {
          trigger vibration alarm
        }
      }
      check if wifi is available?
        yes {
          send sensor data to influx db
        }
      }
      sleep(10)
    }