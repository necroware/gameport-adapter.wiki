You would like to rename the "Arduino Micro" entry in the game controller devices list to something else or would even like to distinguish several Necroware gameport adapters connected at once?

Like this:

![ncware](https://user-images.githubusercontent.com/14175483/212473537-95509485-cfb9-4052-b762-34843f0dd974.jpg)

(The first two entries are separate Necroware gameport adapters, the third entry is actually a real "SideWinder Precision 2" USB-Joystick)

To rename the "Adruino Micro" default name, follow these steps:

1. open the `boards.txt` file in path:

    Windows: `C:\Users\<username>\AppData\Local\Arduino15\packages\arduino\hardware\avr\<version>\`

    Linux: `/home/<username>/.arduino15/packages/arduino/hardware/avr/<version>/`

2. add the following text at the very bottom(!) of the file and save the changes:
```
micro.build.usb_product="Necroware Gameport Adapter #1"
micro.build.vid=0x2341
micro.build.pid=0x8036
```

3. open the Adruino IDE and flash the connected Arduino Micro as you normally would

4. now the connected device will show up as `Necroware Gameport Adapter #1` in the game controller devices list  (see screenshot above)

    If it **still** shows up as "Adruino Micro" in Windows, open REGEDIT.EXE and delete the key
    `HKEY_CURRENT_USER\System\CurrentControlSet\Control\MediaProperties\PrivateProperties\Joystick\OEM\VID_2341&PID_8036`
    which will reset the USB device name. (Sorry, I don't know how to reset USB device names in Linux.)

5. If you have several gameport adapter at hand, repeat the above steps for the 2nd, 3rd, etc. gameport adapter. However, make the following changes in the `boards.txt` file, i.e. always increment the ".pid" value by 1 and change the name accordingly:
```
micro.build.usb_product="Necroware Gameport Adapter #2"
micro.build.vid=0x2341
micro.build.pid=0x8037
```

Depending on the used Adruino board, you might instead need to change `vid=0x2341 pid=0x8037` to `vid=0x1B4F pid=0x9206`

see also https://github.com/necroware/gameport-adapter/issues/44