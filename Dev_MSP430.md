### Ti MSP430F5529 Documents

* [MSP430F5529 Wiki Page](http://processors.wiki.ti.com/index.php/MSP430F5529_LaunchPad)
* [MSP430x5xx Family PDF](http://www.ti.com/lit/ug/slau208o/slau208o.pdf) - 1000+ pages.
    * Has the bulk of the architecture documentation.
* [MSP430F5529 Errata Sheet](http://www.ti.com/lit/er/slaz314p/slaz314p.pdf) - 40 pages.
* [MSP430F552x Specs Sheet](http://www.ti.com/lit/er/slaz314p/slaz314p.pdf) - 130 pages.
    * Has hardware details, not sure how to use this.
* [Starting a USB Design](http://www.ti.com/lit/an/slaa457a/slaa457a.pdf)
* [MSP430x5xx Quick Start Guide](http://www.ti.com/lit/an/slaa395/slaa395.pdf)
* [Launchpad Dev Kit Guide](http://www.ti.com/lit/ug/slau533c/slau533c.pdf) - 60 pages.
* [Launchpad Product Page](http://www.ti.com/tool/MSP-EXP430F5529LP)
* [Programming Launchpad via JTAG](http://www.ti.com/lit/ug/slau320v/slau320v.pdf)
* [Programmers Guide USB API Stack](http://uglyduck.ath.cx/PDF/TexasInstruments/MSP430/usblib430/Programmers_Guide_MSP430_USB_API.pdf)
* [Examples Guide USB API Stack](http://fiona.dmcs.pl/~pzajac/pliki/SMwZW/Examples_Guide_MSP430_USB.pdf)
* [Launchpad Intro](http://www.ti.com/lit/ml/slau536/slau536.pdf) - 2 pages, not worth reading.


### Ti USB Developer Package

Turns out you need a dev kit to effectively integrate a project into the provided API.

Download "MSP430USBDevelopersPackage_5_00_01.zip" here: http://software-dl.ti.com/msp430/msp430_public_sw/mcu/msp430/MSP430_USB_Developers_Package/latest/index_FDS.html

Page of examples: http://mykyta.info/msp430/_p_g__e_x_a_m_p_l_e__u_s_b.html

#### Setup your USBAPI toolchain

Get the delopers package zip from above, and extract it somewhere. Looking through its contents you now have driverlib, examples, and USB_API.

**Driverlib** appears to be a new thing since we took CPE323 with MSP430 architecture. It looks like Ti's attempt to "Arduino-ify" their MSP lineup in code (how does this connect or compare with Energia?). I'm not really a fan, but we have to use it in order for the USB API to compile, and it's BSD licensed -- which is nice.

**Examples** are always nice, the important thing here is that they include makefiles! We'll be able to use them as a leaping off point to developing prototype firmware. From the keyboard example, the USB API + driverlib appears to make writing USB compatible firmware pretty straightforward.

**USB_API** is the real folder we're after. Here are the source files to hook into from our firmware source and make things happen.

Copy the driverlib and USB_API folders into your source path and tie them into the modified makefiles. You should now be able to compile code! Look at the mspdebug section below for instructions on flashing to the device.

### mspdebug with F5529 and tilib

mspdebug is my current program of choice to flash compiled .elf files to MSPs, it's a clean approach that doesn't get too weighed down like the other AUR utilities available.

To use mspdebug with a G2231, use the rf2500 driver. To use with a F5529 launchpad you need the tilib driver, which takes some setup.

* First -- ugh -- you need to get energia. I hate it, but haven't found another way to get the most current version of the libmsp430.so library.
* Next, find the location of file libmsp430.so
* Then run mspdebug like so:
<pre>
LD_LIBRARY_PATH=/opt/energia/hardware/tools/msp430/bin mspdebug tilib -d /dev/ttyACM0
</pre>
