## Overview:
When creating a character, you can choose to register to certain phone events, doing so will let the system know that your character is expecting to be notified when these events occurs.

## Event list:
here is the list of all the available phone events, with a brief explanation about them:

* `ACTION_POWER_CONNECTED`: Indicates that the user start charging the device.

* `ACTION_POWER_DISCONNECTED`: Indicates that the user stop charging the device.

* `BATTERY_LOW`: Indicates low battery condition on the device.

* `BATTERY_OKAY`: Indicates the battery is now okay after being low.

* `CONFIGURATION_CHANGED_PORTRAIT`: Device orientation was changed to Portrait.

* `CONFIGURATION_CHANGED_LANDSCAPE`: Device orientation was changed to Landscape.

* `DEVICE_STORAGE_LOW`: Indicates low storage condition on the device.

* `DEVICE_STORAGE_OK`: Indicates low storage condition on the device no longer exists

* `DREAMING_STARTED`: Indicates that the system entered the dreaming mode.

* `DREAMING_STOPPED`: Indicates that the system existed the dreaming mode.

* `HEADSET_PLUG_ON`: Indicates that a headset was plugged to the phone.

* `HEADSET_PLUG_OFF`: Indicates that a headset was unplugged from the phone.

* `MEDIA_BUTTON`: Indicates that the 'Media' button was pressed.

* `MEDIA_SHARED`: Indicates a sharing process via USB.

* `NEW_OUTGOING_CALL`: Indicates that the user is calling someone.

* `PACKAGE_ADDED`: Indicates that a new application was installed.

* `SCREEN_OFF`: Indicates that the device screen was turned off.

* `SCREEN_ON`: Indicates that the device screen was turned on.

* `TIMEZONE_CHANGED`: Indicates that the timezone was changed.

* `CLOSE_SYSTEM_DIALOGS`: Indicates that the user pressed the Minimize button or the Application lister button.

* `DOCK_EVENT`: Indicates changes in the physical docking state of the device.

* `GTALK_CONNECTED`: Indicates that a GTalk connection has been established.

* `GTALK_DISCONNECTED`: Indicates that A GTalk connection has been disconnected.

* `INPUT_METHOD_CHANGED`: Indicates that an input method has been changed.

* `LOCALE_CHANGED`: Indicates that The current device's locale has changed.

* `MEDIA_BAD_REMOVAL`: Indicates that the External media was removed from SD card slot, but mount point was not unmounted.

* `MEDIA_EJECT`: Indicates that User has expressed the desire to remove the external storage media.

* `MEDIA_MOUNTED`: Indicates that the External media is present and mounted at its mount point.

* `MEDIA_REMOVED`: Indicates that the External media has been removed.

* `PACKAGE_DATA_CLEARED`: Indicates that The user has cleared the data of a package.

* `PACKAGE_NEEDS_VERIFICATION`: Indicates that a message was Sent to the system package verifier when a package needs to be verified.

* `PACKAGE_REMOVED`: Indicates that An existing application package has been removed from the device.

* `PACKAGE_VERIFIED`: Indicates that a package was verified.

* `PROVIDER_CHANGED`: Indicates that some content providers have parts of their namespace where they publish new events or items that the user may be especially interested in.

* `USER_PRESENT`: Indicates that a user is present after device wakes up (e.g when the keyguard is gone).

* `SMS_RECEIVED`: Indicates that the user received a sms.

* `INCOMING_CALL`: Indicates that the user is receiving a phone call.

* `CALL_ENDED`: Indicates the end of a phone call.

* `CHARACTER_ACTIVATION`: Indicates an activation of a character.

* `AIRPLANE_MODE_ON`: The user has switched the phone into Airplane Mode.

* `AIRPLANE_MODE_OFF`: The user has switched the phone out of Airplane Mode.

* `ON_PICK`: Indicates that the user picked the character.

* `ON_RELEASE`: Indicates that the user released the character.

* `ON_FALLING_LEFT`: Indicates that the user is tilting the device to the left.

* `ON_FALLING_RIGHT`: Indicates that the user is tilting the device to the right.

* `WIFI_ON`: Indicates that the device has been connected to the wifi.

* `WIFI_OFF`: Indicates that the device has been disconnected from the wifi.

* `MOBILE_INTERNET_ON`: Indicates that the device was has been connected to the mobile internet.

* `MOBILE_INTERNET_OFF`: Indicates that the device has been disconnected from the mobile internet.

* `WALLPAPER_CHANGED`: Indicates that the user has changed his wallpaper.

* `BLUETOOTH_CONNECTED`: Indicates that a bluetooth device has been plugged to the phone.

* `BLUETOOTH_DISCONNECTED`: Indicates that a bluetooth device has been unplugged from the phone.