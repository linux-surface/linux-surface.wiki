## Screen flickering
  To solve it:
  1. open `/etc/default/grub`
  2. add `i915.enable_psr=0` to `GRUB_CMDLINE_LINUX_DEFAULT`
  looks like: `GRUB_CMDLINE_LINUX_DEFAULT="i915.enable_psr=0"`

  ref: https://github.com/linux-surface/linux-surface/issues/862#issuecomment-1234634343

## Machine Power State/Operation
Overall: ACPI S4 (platform ACPI hibernation or regular hibernation) / S5 (ACPI shutdown or regular shutdown) don't work, ACPI rebooting and regular rebooting is normal. S0ix operates normally except full suspending and poor-power-saving on S0ix runtime screen-off.
### Shutdown/Hibernation
  - Symptoms: it sticks, the screen becomes totally black, but the light on usb device is still on, it doesn't respond to any keyboard input. If you left it like that, the next morning you'll find it pretty warm, like 50+ degrees. In this case, just hold the power button to force a power off. 
  - Workarounds:
    - Boot to Windows and do shutdown
    - Boot to EFI shell and do `reset -s`, this can be done via scripting, (see section "Setting up power state/operation workaround via EFI Shell" for more information)
### Shutdown/Hibernation
  - Symptoms: not work, it causes random behavior:
    - stuck at screen off, but it's still powered on, same behavior as the above "shutdown/hibernate"
    - auto resume, and then, there will always be a **ticking noise pulse**, that happens every second near the charging port, if listen closely you can hear some white noise. Don't know if it does damage to the hardware, a reboot fixes this.
    - totally powered off
  - Workarounds:
    - Hibernate-to-reboot with shutdown workaround applied, for example:
      - Hibernate-to-reboot and reboot to Windows and shutdown manually
      - Hibernate-to-reboot and reboot to EFI shell and then perform shutdown command (automatically/manually), you can set EFI bootnext to boot to EFI shell automatically when system is rebooted. (see section "Setting up power state/operation workaround via EFI Shell" for more information)

### S0ix
  the full log [s0ix.log](https://github.com/linux-surface/linux-surface/files/10014240/s0ix.log)
  `./s0ix-selftest-tool.sh -r off` shows:
  > Your system achieved the runtime PC10 state during Screen OFF,     
  > but the residency is too low and need to do the further debugging:   0.01%

  It passes the runtime-screen-off check but has a very low score. And after executing the command, there is always the **ticking noise pulse**, which is the same noise described in the 'suspend' section.

## Miscellaneous
### Setting up power state/operation workaround via EFI Shell
1. Getting compiled EFI shell source or prebuilt one. The x86_64 version is required. The EDK2 EFI shell is tested for this workaround. (Sample prebuilt: https://github.com/pbatard/UEFI-Shell ; you can grab prebuilt from non-DEBUG iso file located in latest release, the x86_64 EFI executable file of EFI Shell application is located inside `<iso file>/efi/boot/bootx64.efi`)
2. Copy x86_64 EFI executable file of EFI Shell application to your desired directory path in `<EFI partition>` (ex. `/EFI/EFI_Shell/Shell.efi`) (recommended in EFI partition of local disk, in case using Linux from external disk)
3. For setting-up EFI Shell auto-shutdown scripting, see step 4-5, or else skip these steps
4. Create file in desired directory (ex. /EFI/EFI_Shell/Scripts/shutdown.nsh)
5. Put this line in the file `@reset -s`
6. Read comment and set all the variable and execute the command to create new EFI entry
```
# Remark1: see https://uefi.org/sites/default/files/resources/UEFI_Shell_2_2.pdf for information
# Remark2: for manual shutdown or using EFI shell
#  - SHUTDOWNSCRIPT is not required
#  - remove "-u -@ ./cmdline.bin"
#  - the command from "cd ..." to "iconv ..." is not required
# Path to device file to disk contains selected EFI partition
DISKFILE=/dev/nvme0n1
# selected EFI partition, index start at 1
PARTNUM=1
# entry number do you want to create entry, recommened to be the equals to highest entry number visibled in the command `efibootmgr` added 1.
ENTRYNUM=0006
# Path to EFI Shell executable file relative to selected EFI partition, using backslash
EFIFILE='\EFI\EFI_Shell\Shell.efi'
# Path to auto-shutdown script relative to selected EFI partition, using backslash
SHUTDOWNSCRIPT='\EFI\EFI_Shell\Scripts\shutdown.nsh'
# Name of EFI entry
ENTRYNAME="Auto Shutdown workaround for Surface+Linux"
cd `mktemp -d`
echo -n "-nostartup -noconsoleout -noconsolein -nointerrupt -nomap -noversion $SHUTDOWNSCRIPT" > ./cmdline.text
iconv -f ascii -t ucs-2 ./cmdline.text > ./cmdline.bin
efibootmgr -v -b $ENTRYNUM -c -d $DISKFILE -l "$EFIFILE" -p $PARTNUM -L "$ENTRYNAME" -u -@ ./cmdline.bin
# for disabling the entry so we dont have to worry about entry sorting
efibootmgr -b $ENTRYNUM -A
```
7. After that you can boot to new EFI entry to perform shutdown, you could also use efibootmgr -n <Entry Number> to temporarily boot to selected entry after reboot.