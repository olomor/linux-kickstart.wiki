# Requirements
Linux os
Original ISO image from Oracle repository
10GB of free disk space

## Step-by-step OracleLinux 7

EXTRACT MEDIA

Mount and copy original iso

```bash
mount /dev/cdrom /mnt
mkdir /iso
cd /iso
cp -pRf /mnt/* . -v
```

Insert Kickstart script

Copy the script "ks.cfg" into the home of iso image at folder "/iso"

ADJUST BOOT MENU

At file "/iso/isolinuix/isolinux.cfg", on header of file, change boot timeout from 60 seconds to 5

```bash
timeout 50
```

So insert the options "inst.text inst.ks=cdrom:/ks.cfg" at "append initrd" line, or this text before line "^label linux$" at file

```bash
label linuxminimal
  menu label ^Install Oracle Linux 7.9 (minimal)
  menu default
  kernel vmlinuz
  append initrd=initrd.img inst.stage2=hd:LABEL=OL-7.9\x20Server.x86_64 inst.text inst.ks=cdrom:/ks.cfg
```

MAKE ISO

It's very important that options -V -volset and -A contains the same text of the "LABEL" option at file "isolinux.cfg", whenever the system will not find the boot image.

```bash
genisoimage -U -r -v -T -J \
  -joliet-long -V "OL-7.9 Server.x86_64" \
  -volset "OL-7.9 Server.x86_64" \
  -A "OL-7.9 Server.x86_64" \
  -b isolinux/isolinux.bin -c isolinux/boot.cat \
  -no-emul-boot -boot-load-size 4 \
  -boot-info-table -eltorito-alt-boot \
  -e images/efiboot.img -no-emul-boot \
  -o /tmp/ol7-ks.iso .
```

INSERT MEDIA CHECKSUM

Inserts a checksum to be used by option "check media" of menu.

```bash
implantisomd5 /tmp/ol7-ks.iso
```

## Step-by-step OracleLinux 8

Mount dvdrom

```bash
mkdir /mnt/cdrom
mount /dev/sr0 /mnt/cdrom
```

Copy minimal install to temp dir

```bash
mkdir /dev/shm/isoks
cd /dev/shm/isoks
rsync -avrp /mnt/cdrom/[b-z]* .
```

Config boot file "isolinux.cfg" for kickstart.

```bash
isocfgfile='isolinux/isolinux.cfg'
( 
grep -B 99999 '^label linux$' $isocfgfile |head -n-1 \
&& ( sed -n '/^label linux$/,/^$/p' $isocfgfile  \
   |sed -r 's|quiet|inst.text inst.ks=cdrom:/ks.cfg|g ; s|(^[ ].*menu.*)|\1 (KickStart)|g'\
   ) \
&& grep -A 99999 '^label check$' $isocfgfile 
) >isolinux.cfg
sed -r 's/(^timeout)( .*)$/\1 60/g' -i isolinux.cfg 
sed '/^[ ].*menu default/d' -i isolinux.cfg
sed '/Kickstart/a\  menu default' isolinux.cfg
mv -vf isolinux.cfg $isocfgfile
```