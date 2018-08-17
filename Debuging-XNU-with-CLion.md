# CLion, GDB & Qemu

## Pre requisites:
* First of all I'm assuming you already read and have a working Qemu emulator as described [here](https://worthdoingbadly.com/xnuqemu2/)

* Edit ./runqemu.sh, add `&` after `$@`.

## Getting CLion to build XNU

* Install the Makefile plugin from Jetbrains

* Go to Configurations > Edit configurations... > + > Makefile

* Fill with the following:

  - Makefile: <PATH TO XNU>/Makefile
  - Arguments: -j8
  - Working directory: <PATH TO XNU>
  - Enviroment Variables:
  
      SDKROOT=iphoneos.internal (or the name of the sdk where you installed the headers [Wiki](https://github.com/Darm64/XNU/wiki/Building-XNU)) // I would recommend copying your iPhoneOS.sdk, renaming it iPhoneOS.internal.sdk, changing Info.plist and installing all the headers there... 

      //ToDo: Create Wiki on how to do this.
      
      ARCH_CONFIGS=ARM64
      
      KERNEL_CONFIGS=DEBUG
      
      BUILD_WERROR=0

* Next create a GDB Remote Debug:

  - target remote args: 127.0.0.1:1234
  - symbol file: <PATH TO XNU>/BUILD/obj/mach.debug
  - sysroot: <PATH TO XNU>/BUILD/obj/

  * Add as Before Launch the makefile configuration you just created.

  * Add an external tool, make it so that bash runs your runqemu.sh script

* Run your GDB Remote Debug

* Enjoy

// Note, I'm about to fall asleep, will update tomorrow. If you can successfully debug then feel free to join. Also, use the dtb from iOS 11.2.5.
  
  