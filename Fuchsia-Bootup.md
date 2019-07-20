## Zircon bootup
 Zircon receives command-line arguments from bootloader for how the system should be booted up. This option could be enabled or disabled at the command line by setting `option=false`.

Commands received from bootloader are a mix of options for kernel as well as userspace bootup. Commands which are intended to the kernel is processed at the kernel space itself and the remaining command is transferred to userspace bootup for `user boot` and `device manager i.e. devmgr` receives these options.

devmgr reads configuration form /boot/config/devmgr which could be overridded by kernel.

## Userspace bootup

After Kernel is booted up, user space is kickstarted with bootsvc as being the first program to come up. Bootsvc then brings up many system core services:
1. Filesystem service with bootfs which is /boot partition
2. Loader service started from bootfs

And after these services, it starts one program based on provided in kernel command line file. Kernel command-line file is placed at the root of the file system with name cmdline i.e. `/cmdline`.

A typical cmdline file looks like:  
`bootserver zircon.bin bootfs.bin -- gfxconsole.font=18x32 gfxconsole.early=false`  

Here, since `bootsvc.next` is not provided default will be` /bin/devmgr`.

