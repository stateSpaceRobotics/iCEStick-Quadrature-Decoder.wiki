# Overview
This feature branch implements an I2C Slave driver. This device is capable of receiving instructions via I2C from a master I2C device. These instructions command the driver to load and send one of at least 16 32-bit registers back over the I2C line to the master device.

# References
* [Simple (and less reliable) I2C Slave](http://www.fpga4fun.com/I2C.html)
* [Full I2C Slave (much more reliable)](https://opencores.org/project,i2cslave)
* [Another I2C Slave](https://dlbeer.co.nz/articles/i2c.html)
