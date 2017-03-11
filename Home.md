# My stupid plan:

 * Windows 2000(!) VM + M-Crew
 * usb sniffing of some sort
 * some fiddling with pyUSB (because why not)
 * ...
 * profit? (lawyers: I'm joking)


# Hardware:

PyUSB [tutorial](https://github.com/walac/pyusb/blob/master/docs/tutorial.rst) boilerplate seems to work...

    DEVICE ID 054c:0034 on Bus 020 Address 012 =================
     bLength                :   0x12 (18 bytes)
     bDescriptorType        :    0x1 Device
     bcdUSB                 :  0x110 USB 1.1
     bDeviceClass           :   0xff Vendor-specific
     bDeviceSubClass        :    0x0
     bDeviceProtocol        :    0x0
     bMaxPacketSize0        :   0x40 (64 bytes)
     idVendor               : 0x054c
     idProduct              : 0x0034
     bcdDevice              :  0x100 Device 1.0
     iManufacturer          :    0x1 xxxx
     iProduct               :    0x2 PCLK-MN10
     iSerialNumber          :    0x0 
     bNumConfigurations     :    0x1
      CONFIGURATION 1: 100 mA ==================================
       bLength              :    0x9 (9 bytes)
       bDescriptorType      :    0x2 Configuration
       wTotalLength         :   0x20 (32 bytes)
       bNumInterfaces       :    0x1
       bConfigurationValue  :    0x1
       iConfiguration       :    0x2 PCLK-MN10
       bmAttributes         :   0x80 Bus Powered
       bMaxPower            :   0x32 (100 mA)
        INTERFACE 0: Reserved ==================================
         bLength            :    0x9 (9 bytes)
         bDescriptorType    :    0x4 Interface
         bInterfaceNumber   :    0x0
         bAlternateSetting  :    0x0
         bNumEndpoints      :    0x2
         bInterfaceClass    :    0x0 Reserved
         bInterfaceSubClass :    0x0
         bInterfaceProtocol :    0x0
         iInterface         :    0x0 
          ENDPOINT 0x1: Bulk OUT ===============================
           bLength          :    0x7 (7 bytes)
           bDescriptorType  :    0x5 Endpoint
           bEndpointAddress :    0x1 OUT
           bmAttributes     :    0x2 Bulk
           wMaxPacketSize   :   0x40 (64 bytes)
           bInterval        :    0x0
          ENDPOINT 0x82: Bulk IN ===============================
           bLength          :    0x7 (7 bytes)
           bDescriptorType  :    0x5 Endpoint
           bEndpointAddress :   0x82 IN
           bmAttributes     :    0x2 Bulk
           wMaxPacketSize   :   0x40 (64 bytes)
           bInterval        :    0x0

now what? 