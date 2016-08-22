# BeagleScope
BeagleScope, a project that aims to empower your beagleboard by providing with generic ways to use all the nifty features of the board, specially, the PRUs.

## Welcome
Open source hardware based organization [beagleboard.org](https://beagleboard.org) offers some cool embedded Linux boards. These boards are far more superior than most of the other boards in terms of specifications, the only downside being, the boards lack generic software support to use some of its nifty features.

**Here comes the BeagleScope project to rescue.** 
Beaglescope project was started as one of the Google Summer of Code-2016 projects, under [beagleboard.org](https://beagleboard.org). The aim is to offer with generic software stack that would provide with ready to use softwares and examples for developers to use some of the boards' great features. The final product of the project is expected in the form of generic chunks of code that would allow you to use the PRUs on beaglebone black/green as parallel data interface.

## How is this useful ?
Imagine the case you want to do some real-time testing with high speed ADC or some image sensor module. You can do this either with the help of an FPGA or a high-speed differential serial data interfaces. Both of these options are expensive and you will still need to do quite a amount of setup to get this working.

The project uses real-time processors, AKA PRU, on the beaglebone black/green to provide with a parallel interface for the device. It further offer all the software support you need to get data out of the device straight to the user-space. What you would need is just the device driver for that device.
  
Though the main aim of the project is the parallel interface, but as a use-case of this software stack, the project also proposed developing a 40MSPS Oscilloscope using the [DC782A-P ADC evaluation board](http://www.digikey.com/product-detail/en/linear-technology/DC782A-P/DC782A-P-ND/4766042). This would make the project more exciting and useful as it is.
 
## So what is parallel interface ?
Well, the Linux kernel has good support for serial buses like SPI, I2C etc. The kernel still do not has support for a parallel-data-transfer subsystem. There might be some custom support for specific purposes, but no well-documented support. 

The project aims to expose a friendly and well-documented interface for device-drivers and platform drivers to use the PRUs as a parallel bus. In order to be friendly, the interface will be implemented to offer APIs similar to those exposed by well know buses like the SPI and the I2C.

## Generic Code
The generic part of the project is important. The code that will be developed has to be reusable to masses, and therefore needs to be in form of modules. For the best integration and to make it easy to use, the kernel side of the project can be implemented the way all other buses like the SPI, I2C etc are implemented.
This in-turn means that the software stack will be as : 

1. The platform specific driver - This driver will be the closest to the hardware and the will differ from platform to platform. More details can be found on the [platform driver page]().
2. The core bus driver - An all-inclusive, bus core driver that would provide with APIs for the platform driver and the device driver for all the data transactions. More information can be found on the [core bus driver]()
3. The device driver - The device driver that would be for specific to the device that has to be connected onto the bus. The device drivers will use APIs exported by the core bus driver, as is the case with all other bus drivers. More information can be found on the [device driver page]() 

This further will become clear with the following diagram : 
![wiki_generic_fs_stack.png](https://github.com/ZeekHuge/BeagleScope/blob/port_to_4.4.12-ti-r31%2B/docs/wiki_generic_sf_stack.png)