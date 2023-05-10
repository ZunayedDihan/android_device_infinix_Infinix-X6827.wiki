Welcome to the android_device_infinix_Infinix-X6827 wiki!

## I not see issues tab so I'm writing here just now for you know.

#### For android.hardware.boot@1.0-impl-1.2-mtkimpl.so you can has this file from two ways:
 - Unpack boot.img and look `/ramdisk/system/lib64/hw`;
 - Unpack vendor.img from super.img and look `/vendor/lib64/hw`.

Now you put file in `/system/lib64/hw` folder of your repo like same example of this: https://github.com/lopestom/twrp_device_ulefone_Note_11P/tree/android-11.0/recovery/root/system/lib64/hw

#### For mtk_plpath_utils you can has this file from two ways:
 - Unpack boot.img and look `/ramdisk/system/bin`;
 - Unpack vendor.img from super.img and look `/system/bin`.

Now you put file in `/system/bin` folder of your repo like same example of this: https://github.com/lopestom/twrp_device_ulefone_Note_11P/tree/android-11.0/recovery/root/system/bin

### You need look and fix structure of `/recovery/root` like this: https://github.com/lopestom/twrp_device_infinix_x697/tree/A11/recovery/root

##### If you want compiling that files from your repo
Use this: https://github.com/lopestom/android_hardware_mediatek


