### USRP
* `uhd` stands for USRP Hardware Driver
* `uhd_find_devices`: USRP Hardware Driver Discovery Utility
  - Find UHD-supporting Software Radio Peripherals attached by USB, network or embedded configuration.
  - The UHD package is the universal hardware driver for Ettus Research products.
* Firmware and FPGA Images
  - Every USRP device must be loaded with special firmware and FPGA images. The methods of loading images into the device vary among devices:
  - The UHD images downloader downloads UHD images compatible with the host code and places them in the default images directory. The download script is typically installed into your `$PATH `and can be invoked by calling `uhd_images_downloader`
  - It can also be found at: `<install-path>/lib/uhd/utils/uhd_images_downloader.py`
  By default, it installs images to: `<install-path>/share/uhd/images`
  - The UNIX-based installers will install the images into `/usr/share/uhd/images`

### Device properties
* Properties of devices attached to your system can be probed with the `uhd_usrp_probe` program
* This program `uhd_usrp_probe` constructs an instance of the device and prints out its properties, such as detected daughterboards, frequency range, gain ranges, etc...
