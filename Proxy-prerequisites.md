1. Disable SELinux in proxy or change tftp boot permissions.
2. Copy wimboot to the proxy server/s, for example:
`cp -av ~/wimboot-2.6.0-signed/wimboot /var/lib/tftpboot/boot/`
3. Copy syslinux required files, for example:  
```
cp -av syslinux-5.01/com32/elflink/ldlinux/ldlinux.c32 /var/lib/tftpboot/
cp -av syslinux-5.01/com32/lib/libcom32.c32 /var/lib/tftpboot/
cp -av syslinux-5.01/com32/libutil/libutil.c32 /var/lib/tftpboot/
cp -av syslinux-5.01/com32/modules/linux.c32 /var/lib/tftpboot/
mv /var/lib/tftpboot/pxelinux.0 /var/lib/tftpboot/pxelinux.0.old
cp -av syslinux-5.01/core/pxelinux.0 /var/lib/tftpboot/
cp -av syslinux-5.01/com32/menu/vesamenu.c32 /var/lib/tftpboot/
cp -av syslinux-5.01/com32/chain/chain.c32 /var/lib/tftpboot/
```