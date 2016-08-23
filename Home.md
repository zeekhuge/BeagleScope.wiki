# BeagleScope
BeagleScope, a project that aims to empower your beagleboard by providing with generic ways to use all the nifty features of the board, specially, the PRUs.

*Would like to contribute ? Please head onto [this link](https://github.com/ZeekHuge/BeagleScope/blob/port_to_4.4.12-ti-r31%2B/quickstart.md).*

## Welcome
Open source hardware based organization [beagleboard.org](https://beagleboard.org) offers some cool embedded Linux boards. These boards are far more superior than most of the other boards in terms of specifications, the only downside being, the boards lack generic software support to use some of its nifty features.

**Here comes the BeagleScope project to rescue.** 
Beaglescope project was started as one of the Google Summer of Code-2016 projects, under [beagleboard.org](https://beagleboard.org). The aim is to offer with generic software stack that would provide with ready to use softwares and examples for developers to use some of the boards' great features. The final product of the project is expected in the form of generic chunks of code that would allow you to use the PRUs on beaglebone black/green as parallel data interface.

## How is this useful ?
Imagine the case you want to do some real-time testing with high speed ADC or some image sensor module. You can do this either with the help of an FPGA or high-speed differential serial data interfaces. Both of these options are expensive and you will still need to do quite a amount of setup to get this working.

The project uses real-time processors, AKA PRU, on the beaglebone black/green to provide with a parallel interface for the device. It further offer all the software support you need to get data out of the device straight to the user-space. What you would need is just the device driver for that device.
  
Though the main aim of the project is the parallel interface, but as a use-case of this software stack, the project also proposed developing a 40MSPS Oscilloscope using the [DC782A-P ADC evaluation board](http://www.digikey.com/product-detail/en/linear-technology/DC782A-P/DC782A-P-ND/4766042). This would make the project more exciting and useful as it is.
 
## So what is parallel interface ?
Well, the Linux kernel has good support for serial buses like SPI, I2C etc but it still do not has support for a parallel-data-transfer subsystem. There might be some custom support for specific purposes, but no well-documented support. 

The project aims to expose a friendly and well-documented interface for device-drivers and platform drivers to use the PRUs as a parallel bus. In order to be friendly, the interface will be implemented to offer APIs similar to those exposed by well know buses like the SPI and the I2C.

## Generic Code
The generic part of the project is important. The code that will be developed has to be reusable to masses, and therefore needs to be in form of modules. For the best integration and to make it easy to use, the kernel side of the project can be implemented the way all other buses like the SPI, I2C etc are implemented.
This in-turn means that the software stack will be as : 

1. The platform specific driver - This driver will be the closest to the hardware and will differ from platform to platform. More details can be found on the [platform driver page](https://github.com/ZeekHuge/BeagleScope/wiki/Platform-driver).
2. The core bus driver - An all-inclusive, bus core driver that would provide with APIs for the platform driver and the device driver for all the data transactions.
3. The device driver - The device driver that would be for specific to the device that has to be connected onto the bus. The device drivers will use APIs exported by the core bus driver, as is the case with all other bus drivers. More information can be found on the [device driver page](https://github.com/ZeekHuge/BeagleScope/wiki/Device-driver). 

This further will become clear with the following diagram : 
![wiki_generic_fs_stack.png](https://github.com/ZeekHuge/BeagleScope/blob/port_to_4.4.12-ti-r31%2B/docs/wiki_generic_sf_stack.png)

## Cool ! But, GSoC ends now, what about the project ?
Yeah, GSoC is a 3 month program and the 3 month time period ends on 23rd August 2016 as the [time-line says](https://developers.google.com/open-source/gsoc/timeline). The project will still be under development and I will keep on contributing to it to achieve all of its goals. I will further try to get the code mainlined to the Linux Kernels.

As of now, following things have been developed :
* [BeagleScope](https://github.com/ZeekHuge/BeagleScope)
  * Notes : 
    * [clpru_and_C_usage.notes](https://github.com/ZeekHuge/BeagleScope/blob/port_to_4.4.12-ti-r31%2B/docs/clpru_and_C_usage.notes) : Highlighting some limitations and usage information about the clpru - PRU C compiler
    * [current_remoteproc_driver.notes](https://github.com/ZeekHuge/BeagleScope/blob/port_to_4.4.12-ti-r31%2B/docs/current_remoteproc_drivers.notes): Highlighting some of the current capabilities and insight into working of the remoteproc driver.
  * Programmable Real Time units
    * [firmware](https://github.com/ZeekHuge/BeagleScope/tree/port_to_4.4.12-ti-r31%2B/firmware) : 
            The firmware that can sample 8bit wide data at frequencies lower than 25MHz. It can sample continuously in cycle and transfer data in form of data blocks using BLOCK_READ mode or can take a single sample using RAW_READ mode.
    * [Various examples](https://github.com/ZeekHuge/BeagleScope/tree/port_to_4.4.12-ti-r31%2B/examples/firmware_exmples) : 
      * [pru_blinky](https://github.com/ZeekHuge/BeagleScope/tree/port_to_4.4.12-ti-r31%2B/examples/firmware_exmples/pru_blinky) : The example to make a blinky on PRUs
      * [pur_logic_replicate](https://github.com/ZeekHuge/BeagleScope/tree/port_to_4.4.12-ti-r31%2B/examples/firmware_exmples/pru_logic_replicate) : To input logic on an input pin and reproduce it on an output pin.
      * [pru1_to_pru0_to_arm](https://github.com/ZeekHuge/BeagleScope/tree/port_to_4.4.12-ti-r31%2B/examples/firmware_exmples/pru1_to_pru0_to_arm) : example in which pru1 interrupts pru0 which further sends a message to arm.
      * [PRU_inline_asm_blinky](https://github.com/ZeekHuge/BeagleScope/tree/port_to_4.4.12-ti-r31%2B/examples/firmware_exmples/PRU_inline_asm_blinky) : Example to make a blinky using inline assembly.
      * [pur_pi_state_reader](https://github.com/ZeekHuge/BeagleScope/tree/port_to_4.4.12-ti-r31%2B/examples/firmware_exmples/pru_pin_state_reader) : example to send logic-state of an input pin as a message to the userspace
  * Linux kernel
    * [Example](https://github.com/ZeekHuge/BeagleScope/tree/port_to_4.4.12-ti-r31%2B/examples/kernel_examples) :
      * [n-blinky](https://github.com/ZeekHuge/BeagleScope/tree/port_to_4.4.12-ti-r31%2B/examples/kernel_examples/n-blinky) : an example to show development of an rpmsg-client driver and associate a firmware with it.
    * The project has to be developed in 2 steps:
      * Step 1 - [beaglescope_driver](https://github.com/ZeekHuge/BeagleScope/blob/cfe0217ad3e89d59c4d7dff8f137740313760398/driver/beaglescope_driver.c) : 
        A single driver that registers itself as a rpmsg-client driver, it configures the PRU according to the given sampling frequency and starts sampling the data. The driver samples at 50% duty cycle and can sample at max 20MHz of sampling rate.
       * Step 2 - [Parallel interface](https://github.com/ZeekHuge/BeagleScope/tree/port_to_4.4.12-ti-r31%2B/driver)
         * [A platform driver pi-bus, specific to this platform](https://github.com/ZeekHuge/BeagleScope/blob/port_to_4.4.12-ti-r31%2B/driver/pi-bus.c). The driver That register itself as a rpmsg-client driver and then as platform driver and binds with the platform-device associated with the pibus0 node (the node that represents a virtual parallel host in the device tree).
         * [A generic core-bus driver named as parallel_interface](https://github.com/ZeekHuge/BeagleScope/blob/port_to_4.4.12-ti-r31%2B/driver/parallel_interface.c). The core-bus device provides all the APIs required to register a device and a driver, except the devm_* based, managed APIs. It thus provides a mechanism to register a device driver and a platform-driver to provide device-to-driver bindings.
          * [Some modifications in the beaglescope_driver](https://github.com/ZeekHuge/BeagleScope/blob/port_to_4.4.12-ti-r31%2B/driver/beaglescope_driver.c) to make it register onto the parallel_interface core-driver with some dummy probe and remove functions.
  * Testing work
     The ADC EVM DC782A-P was tested with PRUs being a clock source with a clock driver circuit and the it was found to be working.


## Releases by now :
Though the project is quite young, [0.1 version](https://github.com/ZeekHuge/BeagleScope/releases/tag/v0.1) has been released. To use this release, please head on to [this link](https://github.com/ZeekHuge/BeagleScope#how-to-use-releases).


## Next release :
The next release with all the bugs/problems stated in v0.1 has already been developed with [this commit](https://github.com/ZeekHuge/BeagleScope/commit/cfe0217ad3e89d59c4d7dff8f137740313760398#diff-befba216cbbf53e2d0acd5e533f3ca27). Further testing is in progress and till now, data integrity at a sampling rate of 5MHz has been checked. Hence, its for sure that you will get the correct data at any frequency less than or equal to 5MHz. The next release will be released once the data testing is complete.


## Whats more ?
If you would like to see how this project came up, you can find weekly project reports on this [link](https://groups.google.com/forum/#!topic/beagleboard-gsoc/aSFxmYjrWuA).
Also, along the project, I have been able to develop posts on my website 'https://zeekhuge.me' to make kernel development on BeagleBone boards easy. New posts will be added soon, along with new examples for PRU programming.