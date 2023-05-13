I ran into this issue, display link drivers works well with default Kernel settings / installation on Fedora but after installing the custom kernel for surface pro, display link drivers no longer works. Is there any way to bring up the Grub Menu back in order to choose what Kernel we can boot into? 
Since I issued this command below 
  sudo grubby --set-default /boot/vmlinuz*surface*
My surface Pro always boots into Surface pro kernel and display link drivers do not work. Is there anyway to reverse that, and list all kernels to boot from?

Thanks! 