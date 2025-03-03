Initial OBAl was using old linux kernel that has 'CONFIG_STRICT_DEVMEM=y' and to overcome this issue, the kernel must be recompiled with 'CONFIG_STRICT_DEVMEM=n'. That was a big headache.

Currently, the new releases of RPI operating system "Bookworm" has CONFIG_STRICT_DEVMEM set to "no" by default. To verify this please try on your RPI : 

    $ sudo modprobe configs
    $ zcat /proc/config.gz | grep STRICT_DEVMEM
    # CONFIG_STRICT_DEVMEM is not set

Initial OBAL was based on 32-bit which limit the speed of the system since the application access 32 bits then 32 bits in the memory.


OBAL_V2 is based on 64-bit Bookworm. 