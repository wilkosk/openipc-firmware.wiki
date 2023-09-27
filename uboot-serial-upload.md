# Flash over serial connection

## upload kernel
Prepare memory for file upload.

`mw.b 0x80600000 ff 1000000;`

Start listening for file upload

`loady 0x80600000;`

Send file uImage.t31 from PC & wait (for picocom use Crtl-A+Ctrl-S).

When fileupload completes write file to flash. Last param (0x001c0e26) in next command is filesize in hex, you can get value from console

`sf probe 0;sf erase 0x50000 0x200000;sf write 0x80600000 0x50000 0x001c0e26;`

## upload rootfs
Prepare memory for file upload.

`mw.b 0x80600000 ff 1000000;`

Start listening for file upload

`loady 0x80600000;`

Send file rootfs.squashfs.t31 from PC & wait (for picocom use Crtl-A+Ctrl-S).

When fileupload completes write file to flash. Last param (0x004fd000) in next command is filesize in hex, you can get value from console

`sf probe 0; sf erase 0x250000 0x500000; sf write 0x80600000 0x250000 0x004fd000;`
