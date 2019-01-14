# Provisiong EFI machine
To provision EFI machine I used iPXE, the template is available as part of the projects,
there are few changes that you need to change in order to make it work.

## 1. Edit dhcpd.conf on your proxy server
In `/etc/dhcp/dhcpd.conf` you can configure which file will be used in order to provision the machine, by default you can see grub2 and pxelinux files, the architecture is determined by the PXE Loader you selected in the host "Operating System" tab.  
To provision using iPXE, we will change the "None" option which is 00:07 to load ipxe.efi.  
Second change in the file will prevent iPXE loop by sending the iPXE URL to the machine.

This is how your dhcpd.conf bootfile section look like:
```
option architecture code 93 = unsigned integer 16 ;
if exists user-class and option user-class = "iPXE" {
  filename "http://192.168.141.129/unattended/iPXE"; # This one should be your template server - foreman or foreman proxy, depends on your architecture
} elsif option architecture = 00:06 {
  filename "grub2/shim.efi";
} elsif option architecture = 00:07 { # None
#  filename "grub2/shim.efi";
  filename "ipxe.efi";
} elsif option architecture = 00:09 {
  filename "grub2/shim.efi";
} else {
  filename "pxelinux.0";
}
```