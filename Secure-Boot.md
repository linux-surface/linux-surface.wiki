This section details secure boot in combination with `shim`.
If you choose another method (e.g. via `PreLoader`), please refer to the instructions provided by your distribution.
As of 2019-09-29, new binary kernel releases will be signed with one of our secure boot certificates, to allow easier installation and updates.

The idea of secure boot is to only allow trusted software to boot on your PC, and thus lock out potential viruses and rootkits that would otherwise be undetectable by our operating system.
As custom kernels, such as this one, can be built and distributed by anyone, they are considered not trustworthy by your bootloader, and thus, if you have secure boot enabled, won't be allowed to boot.
Luckily there are methods to establish that trust with your bootloader, however, this also means that you have to go through some extra hoops.
In the following, we will focus on `shim`, the default way to acheive this on Ubuntu, Debian, and Fedora.
Please refer to the instructions provided by your distribution on how to set this up.
Note that in some cases, this might already be set up for you.
`shim` is a chainloader (usually) signed by Microsoft, meaning it is inherently trusted by your bootloader and can be used to load other EFI binaries (i.e. kernels) which it deems trustworthy.
To tell `shim` that a kernel is trustworthy, we will, in the following, use signatures via public and private keys.


## Using the Provided Secure Boot Certificate 

For your convenience, future (as of 2019-09-29) binary kernel releases will be pre-signed with one of our secure boot keys.
You can find the corresponding public keys here:

- Debian and Arch Linux based distributions: [qzed/linux-surface/keys/MOK.cer][key-qzed]
- Fedora based distributions: [StollD.cer][key-stolld]

If you use/plan to use secure boot, please make sure that you have enrolled this key before attempting to boot the signed kernel.
To help you enroll this key, we provide packages (`linux-surface-secureboot-mok` for Debian and Arch Linux based distributions or `linux-surface-secureboot` for Fedora based distributions) in the corresponding [[package repositories|Package-Repositories]], which install the key and guide you through the enrollment process.

### Manually Enrolling a Public Key

To manually enroll a public key, we recommend using the `mokutil` tool (install `mokutil-git` for Arch Linux).
Via this, you can manage your trusted secure boot certificates, e.g. view, enroll, or delete them.
To enroll a public key, you need it in x509 DER format (the links above already provide this format).
You can then enroll it using
```
sudo mokutil --import <key.cer>
```
During this, you will get asked for a password.
You can freely choose it, but you will need to remember it to complete the process and manage your key.
To finalize this operation, you need to reboot, which will then bring you to the `MokManager` tool.
Here, you can finally enroll this key via the `Enroll key` option, which you need to confirm with your chosen password.
Please make sure that this is indeed the key you want to enroll.

If you do not trust this key any more, you can delete/revoke it via
```
sudo mokutil --delete <key.cer>
```
You, again, need to choose a password and reboot to complete this operation inside the `MokManager` tool.


## Using your own Key Pair

See [SIGNING.md](https://github.com/qzed/linux-surface/blob/master/SIGNING.md).


---

For further information, you may want to look at the Arch Linux [wiki entry][arch-secureboot] or [this][ubuntu-secureboot] Ubuntu blog entry.


[key-qzed]: https://raw.githubusercontent.com/qzed/linux-surface/master/keys/MOK.cer
[key-stolld]: https://raw.githubusercontent.com/StollD/fedora-linux-surface/master/pkg/linux-surface-secureboot/StollD.cer
[arch-secureboot]: https://wiki.archlinux.org/index.php/Secure_Boot#shim_with_key
[ubuntu-secureboot]: https://ubuntu.com/blog/how-to-sign-things-for-secure-boot