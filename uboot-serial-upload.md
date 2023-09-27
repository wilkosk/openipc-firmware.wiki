Flash over serial connection

#upload kernel
mw.b 0x80600000 ff 1000000;
loady 0x80600000;
#send file uImage.t31 from PC & wait (for picocom use Crtl-A+Ctrl-S)
#last param in next cmd is filesize in hex, you can get value from console
sf probe 0; sf erase 0x50000 0x200000; sf write 0x80600000 0x50000 0x001c0e26;

#upload rootfs
mw.b 0x80600000 ff 1000000;
loady 0x80600000;
#send file rootfs.squashfs.t31 from PC & wait (for picocom use Crtl-A+Ctrl-S)
#last param in next cmd is filesize in hex, you can get value from console
sf probe 0; sf erase 0x250000 0x500000; sf write 0x80600000 0x250000 0x004fd000;
