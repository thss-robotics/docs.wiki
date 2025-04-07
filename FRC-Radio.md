### WiFi Configuration

*By default 2.4 GHz Wi-Fi is disabled.*

Dip Switch #3 (2.4 GHz): This switch controls the enablement of the 2.4 GHz Wi-Fi band on the radio.   

OFF (default): The 2.4 GHz Wi-Fi is typically disabled when the radio is configured for competition use, which primarily utilizes the 6 GHz band for robot communication.

ON: Flipping this switch to the "ON" position enables the 2.4 GHz Wi-Fi access point on the radio.
When enabled and if the radio is not successfully connected to a 6 GHz access point, the radio will broadcast its own 2.4 GHz network with an SSID like "FRC-XXXX" (where XXXX is your team number, possibly with a suffix if configured).   
This 2.4 GHz mode can be useful for initial configuration, direct connection to the robot for testing at home when a separate access point isn't available, or in situations where 6 GHz connectivity is problematic.

> When DIP switch #3 is in the ON position AND a valid connection to an 6GHz 802.11ax Wi-Fi access point is not present, the radio will simultaneously broadcast as a 2.4GHz 802.11ax Wi-Fi access point with the SSID of "FRC-XXYY" where XXYY is the programmed team number. If a suffix is provided, the SSID will be "FRC-XXYY-SUFFIX" where SUFFIX is the programmed suffix identifier.
>
> Once the radio successfully connects to a 6GHz 802.11ax Wi-Fi access point, the 2.4Ghz 802.11ax Wi-Fi access point will shut down until the device is power cycled.
>
> Please keep in mind that when using the Access Point feature enabled by DIP switch #3, radio performance can be severely affected in highly congested 2.4 GHz wireless environments. It is recommended that teams use a SECOND radio and configure it in "Team Access Point Mode".
https://frc-radio.vivid-hosting.net/overview/programming-your-radio-at-home#dip-switch-3-enabled

---