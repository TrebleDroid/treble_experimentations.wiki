### What you need ###

***
* Unlocked Bootloader
* Your Stock `vbmeta.img`
* GSI of your choice
* Time


### Steps to Install GSI ### 

***

Reboot to Fastboot using the command `adb reboot fastboot`<br>
Enter the following the commands:<br><br>
`fastboot erase product`<br>
`fastboot erase system_ext`<br>
`fastboot delete-logical-partition product`<br>
`fastboot delete-logical-partition system_ext`<br>
`fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img`<br>
`fastboot flash system system.img`<br>
`fastboot -w` <br>