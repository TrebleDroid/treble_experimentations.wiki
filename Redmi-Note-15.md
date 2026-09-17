LineageOS-23.2 устанавливается:

fastboot devices

fastboot set_active a

fastboot --disable-verification flash vbmeta vbmeta.img

fastboot reboot fastboot

fastboot flash product_a product_gsi.img

fastboot flash product_b product_gsi.img

fastboot flash system system.img

fastboot -w

fastboot reboot
