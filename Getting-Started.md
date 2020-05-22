# Development Setup
1. Follow modified instructions from https://docs.m5stack.com/#/en/quick_start/m5core/m5stack_core_get_started_Arduino_Windows, the reference instructions are for M5Stack Core, we are working on M5Stick, there is a difference. Ignoring this difference will cause your M5Stick to become unresponsive.
2. Install Arduino IDE - Download Windows Installer instead of the ZIP file for non-admin install
3. Install M5Stick Library from our repo instead of that provided by m5stack.
    * This is also how you would update the library whenever there are breaking changes.
    * Windows:
        * Copy the 'M5StickC-master' folder into your  'Documents\Arduino\libraries\' folder
    * OSX:
        * [a little similar to Windows, let me know if someone tried it out]
4. Skip the factory and Hello World test.
5. Checkout our git repo for code: https://github.com/bettr-xyz/tracestick-firmware. Current code is in /alpha.
6. Install the ArduinoJson library
![](https://lh4.googleusercontent.com/lTYxUp5mog9Fk-tFmkbXt42WIUlqxo5Ch6xnPaY8EpVphfUre6hajIrFdkATcLpCjB6xRgPM5DXx-N8jzmsqOTSn4-cdYpte9jWXsc0v2hAhlVB7eA=w1280)
Before you upload ANY code, open and ensure that Arduino is set to

* Board: M5Stick-C
* Partition Scheme: No OTA (Large App)
![](https://lh5.googleusercontent.com/f752Z-OZWSTic1DBPi-ujyVHwv6M0CSHV5VubTpmMEeIhxIWv5MePSB_BILjL338EIK-IZxBw8jotn_JRlVfBBzQ8rG3nmREUmHIu0R6Q67K1fsgV8w=w1280)
# Hardware
It is known that the shipping times into SG can take quite a while. Another volunteer may have ordered in bulk and kept some stock, please reach out.

* Development & Testing
    * MStick-C
        * [M5Stack Direct](https://www.google.com/url?q=https%3A%2F%2Fm5stack.com%2Fcollections%2Fm5-core%2Fproducts%2Fstick-c&sa=D&sntz=1&usg=AFQjCNG8Aiz0mEGf4G7ci8boqp4e_2kJNw), [Amazon](https://www.google.com/url?q=https%3A%2F%2Fwww.amazon.com%2FM5StickC-Development-Microphone-Interface-Programming%2Fdp%2FB07R48W8R8%2F&sa=D&sntz=1&usg=AFQjCNGrEOQCb-SvpzT1P47i5YmsgAZ31Q), [Digikey (SG)](https://www.google.com/url?q=https%3A%2F%2Fwww.digikey.com%2Fproduct-detail%2Fen%2FK016-C%2F2221-K016-C-ND%2F10492141%3Futm_medium%3Demail%26utm_source%3Doce%26utm_campaign%3D3080_OCE20RT%26utm_content%3Dproductdetail_US%26utm_cid%3D1253028%26so%3D63833585%26mkt_tok%3DeyJpIjoiWVRGaU1XRTRObVJrTlRoaSIsInQiOiI5QmRabVFaalwvWEVUTk1NZjM3U1Z2ekVkMjhJUnlMS1wvejBDYUVUcGQ2V2UxR05CS2tibEljbkdpMWxwSm8xVTVzc0ZDUzVXb2NodjhzS3FWemRkbUFyaGQyNjN0c0ZHaWFzNGFCNXh3RnBRbmwxeXJiZTg0dlc2TUdLdUYxU1A4In0%253Dhttps%3A%2F%2Fwww.digikey.sg%2Fproduct-detail%2Fen%2Fm5stack-technology-co-ltd%2FK016-C%2F2221-K016-C-ND%2F10492141&sa=D&sntz=1&usg=AFQjCNGzuBsrxfNKnWpxMC6LbN6-oaVWaA), [Digikey (USA)](https://www.google.com/url?q=https%3A%2F%2Fwww.digikey.com%2Fproduct-detail%2Fen%2FK016-C%2F2221-K016-C-ND%2F10492141%3Futm_medium%3Demail%26utm_source%3Doce%26utm_campaign%3D3080_OCE20RT%26utm_content%3Dproductdetail_US%26utm_cid%3D1253028%26so%3D63833585%26mkt_tok%3DeyJpIjoiWVRGaU1XRTRObVJrTlRoaSIsInQiOiI5QmRabVFaalwvWEVUTk1NZjM3U1Z2ekVkMjhJUnlMS1wvejBDYUVUcGQ2V2UxR05CS2tibEljbkdpMWxwSm8xVTVzc0ZDUzVXb2NodjhzS3FWemRkbUFyaGQyNjN0c0ZHaWFzNGFCNXh3RnBRbmwxeXJiZTg0dlc2TUdLdUYxU1A4In0%253D&sa=D&sntz=1&usg=AFQjCNEiGgPEZvGLC-8TjKjfV0ampKswuA), [Shopee.sg](https://www.google.com/url?q=https%3A%2F%2Fshopee.sg%2FM5Stack-M5StickC-ESP32-PICO-Mini-IoT-Development-Board-Finger-Computer-with-Color-LCD-i.161750523.3904729461&sa=D&sntz=1&usg=AFQjCNHQbrVdj9kkDiKzxkx9Ned0aQEwmQ)
    * GPS Module
        * [M5Stack Direct](https://www.google.com/url?q=https%3A%2F%2Fm5stack.com%2Fcollections%2Fm5-unit%2Fproducts%2Fmini-gps-bds-unit&sa=D&sntz=1&usg=AFQjCNEEPh4hW99LRxxnLaOL9anyDtcqvA), [Digikey (SG)](https://www.google.com/url?q=https%3A%2F%2Fwww.digikey.sg%2Fproduct-detail%2Fen%2Fm5stack-technology-co-ltd%2FU032%2F2221-U032-ND%2F11200933&sa=D&sntz=1&usg=AFQjCNGCgFsvHgNa-nhkpWMLv5mOBrjT4Q), [Digikey (USA)](https://www.google.com/url?q=https%3A%2F%2Fwww.digikey.com%2Fproduct-detail%2Fen%2Fm5stack-technology-co-ltd%2FU032%2F2221-U032-ND%2F11200933&sa=D&sntz=1&usg=AFQjCNFAoyxSFYIQJv6JCDAWcDrbPXye2w)
    * 18650C Cell Holder [(M5Stack Direct)](https://www.google.com/url?q=https%3A%2F%2Fm5stack.com%2Fcollections%2Fm5-hat%2Fproducts%2Fm5stickc-18650&sa=D&sntz=1&usg=AFQjCNHXJyrAYm_HN6dS2-lbZRL1gqLEoA)
* Other interesting things
    * M5Stack Gray ([Amazon](https://www.google.com/url?q=https%3A%2F%2Fwww.amazon.com%2FMakerFocus-Development-Bluetooth-Expandable-Compatible%2Fdp%2FB076Q92DWD&sa=D&sntz=1&usg=AFQjCNHD8A1DjRUJow92tqacG_GnomS8qw))
    * Thermal Camera module ([M5Stack Direct](https://www.google.com/url?q=https%3A%2F%2Fm5stack.com%2Fcollections%2Fm5-unit%2Fproducts%2Fthermal-camera%3Fvariant%3D16804741939290&sa=D&sntz=1&usg=AFQjCNE43FBl616uyHoOSsaEvAv-l8tsvw))
    * NCIR Temperature Sensor Unit ([M5Stack Direct](https://www.google.com/url?q=https%3A%2F%2Fm5stack.com%2Fcollections%2Fm5-unit%2Fproducts%2Fncir-sensor-unit%3Fvariant%3D16804757373018&sa=D&sntz=1&usg=AFQjCNHEQuS2FAmHpBPAftOKuFHX1C-XSg))
    * PowerC ([M5Stack Direct](https://www.google.com/url?q=https%3A%2F%2Fm5stack.com%2Fcollections%2Fm5-hat%2Fproducts%2Fm5stickc-powerc&sa=D&sntz=1&usg=AFQjCNHOgEs3KGhx9lsZnM9C_vb761CJ5Q))
# Debugging
* [Arduino ESP exception decoder](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fme-no-dev%2FEspExceptionDecoder&sa=D&sntz=1&usg=AFQjCNGqzSWaPzYxQw67f_cnX306WhYutg)
# Mechanical
* git repo for CAD: https://github.com/bettr-xyz/tracestick-cad 
* The standard software for development would be [Autodesk Fusion 360](https://www.google.com/url?q=https%3A%2F%2Fwww.autodesk.com%2Fcampaigns%2Ffusion-360-for-hobbyists&sa=D&sntz=1&usg=AFQjCNGS2kr63_CI7aZq4dxwWXTX_U2Z8A)
    * Its free for personal use
