---
layout: default
title: Virtualization
---

# Virtualization
With virtualization, you can run multiple virtual computers
and therefore multiple operating systems on a single physical device.


## Comparison of different software
- KVM/QEMU/virt-manager/libvirt/Proxmox
  - Good PCIe passthrough support, even for consumer GPUs
  - High-performance network and storage, but this requires installation of custom drivers
    during Windows installation for Windows clients
  - With virt-manager the learning curve is not too high
    - However, using ZFS is highly recommended for a server, and understanding it will take time.
  - TPM support
- Hyper-V
  - The latest Hyper-V Server is no longer available for free. 2019 is the last free version.
  - Does not support passing USB devices from the host
  - GPU passthrough is supported only for enterprise GPUs
  - TPM and TRIM support
  - Good integration with the Windows ecosystem (Active Directory etc.)
  - No support for ZFS and therefore no protection from data corruption
- VirtualBox
  - Cross-platform
  - Good for small testing environments
  - No PCIe passthrough (previous versions had a buggy implementation)
  - As of 2022, TPM and TRIM support are not yet implemented


## Proxmox
These instructions are a work in progress.


### Installation
The
[official ISO installer](https://pve.proxmox.com/wiki/Installation)
does not support encryption of the root partition.
If you want to see official encryption support, please vote on
[the issue](https://bugzilla.proxmox.com/show_bug.cgi?id=2714).

Proxmox does not support Secure Boot either
([Forum 1](https://forum.proxmox.com/threads/does-pve-host-support-secure-boot.99728/),
[Forum 2](https://forum.proxmox.com/threads/how-to-enable-secure-boot-on-pve-6.55831/),
[Reddit](https://www.reddit.com/r/homelab/comments/ddbgd9/does_proxmox_support_secure_boot/)).
This is because Proxmox uses a
[custom kernel](https://pve.proxmox.com/wiki/Proxmox_VE_Kernel),
which would have to be signed with the Microsoft keys,
as the official Debian (and Ubuntu) kernels are.

To use either of these features,
you need to first install Debian and then Proxmox on top of it.
In this case, install Debian with Secure Boot enabled,
as you can easily disable it later in the UEFI/BIOS settings,
but enabling Secure Boot for an installation that has been installed without it
can be more difficult.
Note that enabling Secure Boot also enables kernel lockdown,
which disables access to some features.

After a fresh installation you may want to install a few packages
``` bash
apt-get install console-setup git sudo tmux
```


#### Mortar
[Mortar](https://github.com/noahbliss/mortar)
is a utility that combines the use of Secure Boot and TPM for full validation of both the kernel and the initramfs,
plus automatic decryption of the encrypted root volume.

First install Debian using the [official netinst ISO](https://www.debian.org/download).
To install Mortar, follow both the
[generic](https://github.com/noahbliss/mortar)
and
[Proxmox-specific](https://github.com/noahbliss/mortar/blob/master/docs/proxmox-install.md)
instructions.
Each of them contains info that is missing from the other.
Remember these
- Check beforehand whether your computer has TPM 1.2 or TPM 2.0.
  Having the wrong dependencies installed can break the Mortar boot scripts.
- Reset the TPM and enable both SHA1 and SHA256 banks before starting the operation,
  so you don't forget it and the TPM measurements stabilize.
- Remove "quiet" from `/etc/mortar/cmdline.conf`
- When running `mortar-compilesigninstall`, add the arguments only for the first run!
- After you have run `mortar-compilesigninstall`, the computer should boot directly with Mortar and without GRUB.
  You should not see the GRUB screen if the computer is booting with Mortar.
- At the first reboot after `mortar-compilesigninstall`,
  set Secure Boot to audit mode (or disable it) to allow Mortar to boot.
  - If you can't get Mortar to boot with the Secure Boot custom keys,
    it may be that your motherboard [does not support custom keys with Secure Boot](https://superuser.com/q/1181943).
    This problem is present at least in some HP EliteDesk systems.
- When `./3-tpm1.2-prepluksandinstallhooks.sh` asks
  "If this is the first time running, do you want to attempt taking ownership of the tpm?",
  answer `y` and give a password you have generated.
  - If you made a typo and got the error "Passwords didn't match", run the script again.
- Do not disable the boot partition until you have installed all your hardware and Proxmox!

Once you have installed Mortar, you can install
[Proxmox on top of Debian](https://pve.proxmox.com/wiki/Install_Proxmox_VE_on_Debian_11_Bullseye).
However, please ensure that you're using instructions that correspond to your Debian version.

If Mortar stops working after a BIOS update,
this means that your BIOS has forgotten either the Secure Boot keys or the Mortar boot entry.
To recreate them, you will have to run these again:
``` bash
./1-generatesecurebootkeys.sh
update-initramfs -u
mortar-compilesigninstall /path/to/vmlinuz-kernel-image /path/to/initramfs.img --install-entry
# Now reboot your computer. Configure it to boot Mortar, enable Secure Boot and set Secure Boot to audit mode.
# Header and TPM validation errors are OK on the first reboot.
# Then run:
./2-installsecurebootkeys.sh
# Reboot. Header validation should now pass, but the TPM validation will still fail.
./3-tpm2clevis-prepluksandinstallhooks.sh
mortar-compilesigninstall
# Reboot
```

#### SSH unlock
An encrypted Linux installation can be decrypted remotely by installing an SSH server on the initramfs.
However, if your server has IPMI, using it is a simpler choice.
- [SSH unlock](https://herold.space/proxmox-zfs-full-disk-encryption-with-ssh-remote-unlock/)
- [Encrypted installation](https://medium.com/@pbengert/proxmox-failover-cluster-with-encrypted-root-and-zfs-encrypted-storage-with-auto-unlock-based-on-34e863514cbc)
- [Guide](https://xiu.io/posts/18-proxmox-zfs-fde/)
- [ZFS boot unlock](https://github.com/chungy/zfs-boottime-encryption)


### ZFS
ZFS is very powerful but has a steep learning curve.
Optimal values for its many settings are highly dependent on your workload,
and therefore you should google a lot before creating your ZFS pool.
The
[Arch Wiki article on ZFS](https://wiki.archlinux.org/title/ZFS) and
[OpenZFS documentation](https://openzfs.github.io/openzfs-docs)
are good sources to start with.

ZFS benefits a lot from having high amounts of RAM.
The computer should have at least 4 GB of RAM in total to use ZFS.
To use ZFS deduplication you need 1-5 GB of RAM per 1 TB of storage.
Enabling it is a permanent change that cannot be easily reverted.
For most use cases you should use compression instead.

ZFS compression is a highly useful feature.
Even though it's an extra step in the data pipeline,
modern CPUs are much faster than HDDs,
and therefore according to
[performance tests](https://www.reddit.com/r/zfs/comments/svnycx/a_simple_real_world_zfs_compression_speed_an/)
it can improve throughput.
Unless you have specific needs, you should use LZ4, which is the default.
If you have VM images, text files or other well-compressible data that doesn't need high performance, you can use ZSTD.

[Ars Technica guide](https://arstechnica.com/information-technology/2020/05/zfs-101-understanding-zfs-storage-and-performance/)

[ZFS supports encryption](https://wiki.archlinux.org/title/ZFS#Native_encryption).
However,
[multiple keys are not supported yet](https://github.com/openzfs/zfs/issues/6824).
If you encrypt the entire pool,
[you cannot disable encryption for individual datasets](https://www.reddit.com/r/zfs/comments/bnvdco/zol_080_encryption_dont_encrypt_the_pool_root/).
[Encrypted ZFS can be unlocked with a TPM](https://www.reddit.com/r/zfs/comments/ppo9rl/zfs_encryption_and_tpm/).
However, I recommend that you encrypt your root disk with other means and store the keys of your ZFS pools there.
Such data pools can be
[unlocked at boot time using systemd](https://wiki.archlinux.org/title/ZFS#Unlock/Mount_at_boot_time:_systemd).

Creating the encryption key
``` bash
mkdir /root/zfs
chmod 700 /root/zfs
dd if=/dev/random bs=32 count=1 of=/root/zfs/YOUR_KEY_FILE
chmod 600 /root/zfs/key
```

Creating the pool
``` bash
zpool create \
  -o ashift=12 \ # 4 KB sector size. Absolutely necessary. See the text below for details.
  # Automatic TRIM. This is absolutely necessary if the pool has SSDs or SMR HDDs.
  # Otherwise the performance will degrade over time.
  -o autotrim=on \
  -O encryption=on \
  # -O keyformat=passphrase \ # For external drives only!
  # -O keylocation=prompt \ # For external drives only!
  -O keyformat=raw \ # Use the key file as binary instead of ASCII. See the key creation instructions above.
  -O keylocation=file:///root/zfs/YOUR_KEY_FILE \
  -O xattr=sa \ # Store the extended filesystem attributes along with the data. Good for performance.
  -O dnodesize=auto \ # Set sufficient space for system attributes. Not compatible with having GRUB2 boot directly from this dataset.
  -O compression=on \ # Compression helps performance. lz4 is the default algorithm.
  -O relatime=on \ # Update access time only when it hasn't been updated for 24 hours.
  -m /mnt/NAME_OF_POOL \ # Mount point for the pool
  <NAME_OF_POOL> \
  [raidz(2|3)|mirror] \ # Pool/RAID type
  <NAMES_OF_DISKS> # e.g. /dev/sda etc.
```
"-o" = pool property, "-O" = filesystem property.
Getting ashift right is absolutely essential,
as it cannot be changed later except by completely destroying and recreating the entire pool.
The vast majority of modern HDDs have a sector size of 4 KB, which requires ashift=12 (or greater).
Some SSDs can have a sector size of 8 KB, for which ashift=13 would be optimal.
However, SSD firmware is designed to handle 4 KB writes, and therefore ashift=12 will probably give
practically equal performance.
Therefore, for simplicity I'm using ashift=12 everywhere.
However, some enterprise SSDs are an exception and will require ashift=13.

Creating the datasets
``` bash
# For files
zfs create <YOUR_POOL>/<YOUR_DATASET>
# For photos, movies and large backups
zfs create <YOUR_POOL>/<YOUR_DATASET> -o recordsize=1M
```
Optimal record size depends on the purpose of the dataset
It can be changed later, but it applies for new data only.
For databases, you should use a smaller record size, e.g. 8KB for PostgreSQL.
- [Tuning 1](https://jrs-s.net/2018/08/17/zfs-tuning-cheat-sheet/)
- [Tuning 2](https://klarasystems.com/articles/tuning-recordsize-in-openzfs/)


### Cache
In home use you probably don't need SLOG or L2ARC.
Get at least 128 GB RAM first.

L2ARC can be on a non-mirrored drive.
In general higher size is better, but you will need RAM for indexing the L2ARC.
``` bash
lvcreate -L500G -n zfs-cache target-vg
```

ZLOG should be on a mirrored drive that does not have a large integrated cache.
The size of a ZLOG can be small.
Intel Optane SSDs (16-32 GB) are good choices.
``` bash
lvcreate -L100G -n zfs-log target-vg
```


### Using ZFS for Proxmox VMs
Storing the boot disks of virtual machines directly on ZFS is based on ZVOLs, not ZFS datasets.
ZVOLs have a fixed volblocksize, whereas datasets have a variable record size,
where the setting (default 128 KB, max. 1 MB) is the maximum size.
For virtual machines you should set the volblocksize based on the smallest block size your workload is going to have,
as attempting to write a block smaller than volblocksize hurts performance.

Go to Proxmox -> Datacenter -> Storage -> Add.
Select your ZFS pool. You can use its name as the ID.
Enable
[thin provision](https://www.reddit.com/r/Proxmox/comments/n0cwb0/a_guide_to_thin_provisioning_with_proxmox/)
so that TRIM in the VMs will free up space on the host.
In the Proxmox GUI the volblocksize is simply called "Block Size",
and it's set globally for all ZVOLs created through Proxmox.
If you create ZVOLs manually, you can specify independent volblocksizes for them.
My VMs are going to be running PostgreSQL, and therefore the Proxmox default of 8 KB is good for my purposes.


### ACLs
Full compatibility with Windows clients requires NFS4 ACLs,
[which are not yet supported by ZFS on Linux](https://github.com/openzfs/zfs/issues/4966).
The other options are to
1) Use POSIX ACLs with ZFS, which causes translation issues between the filesystem and Windows clients.
2) Use acl_xattr, which stores the ACLs as xattr attributes.
  The ACL access control is therefore not enforced by the filesystem, and not used for local access.

If you need ACLs, you can enable them after creating the pool or dataset with:
``` bash
zfs set acltype=posixacl <nameofzpool>/<nameofdataset>
```


### Backups and snapshots
- Proxmox has a rather good integrated backup solution
- [zrepl](https://zrepl.github.io/)


### Creating a VM
System
- Machine: q35 (Necessary for PCIe passthrough)
- BIOS: OVMF (UEFI)
- EFI storage: same as for the VM root disk
- SCSI Controller: VirtIO SCSI single
- QEMU Agent: yes (for Linux)
- Add TPM: yes (if you're planning to use the TPM for e.g. SSH client)

Disks
- Bus/Device: [SCSI (virtio-scsi)](https://www.ovirt.org/develop/release-management/features/storage/virtio-scsi.html)
  - VirtIO Block may be faster in some scenarios,
    but it's legacy and should therefore not be used for new installations.
- Discard: yes

CPU
- Cores: If you have many VMs, it's a good idea to set this to 1/2 of your total core count.
  This way a single VM can use many of CPU cores if needed, but can't block the entire CPU.

Network:
- Model: VirtIO (paravirtualized)

When installing the OS, there's little need for LVM, as snapshots can be handled at the Proxmox level.
Therefore, I have chosen to install my Ubuntu VMs without LVM.


### Samba
ZFS has integrated SMB sharing, which uses Samba in the background, but it's rather rudimentary.
For better control over Samba settings you should run Samba separately,
and preferably in an LXC container for isolation.

To mount a host directory to an LXC container, run:
``` bash
pct set XXX -mpY /host_dir,mp=/container_dir
```
where XXX is the container number, and Y is the number of the mount point, starting from 0.

In the Samba settings, set these:
```
vfs objects = acl_xattr
inherit acls = yes
map acl inherit = yes
# Only required for Samba < 4.9.0
# store dos attributes = yes
```


#### Shadow Copy with ZFS snapshots
This is possible, but I haven't tried it myself, since I'm using primarily Linux clients.
- [Instructions](https://forum.openmediavault.org/index.php?thread/43915-install-zfs-snapshot-and-enable-samba-shadow-copy-previous-versions-for-windows/)
- [Instructions 2](https://medium.com/@Dylan.Wang/how-to-use-zfs-zfs-auto-snapshot-package-samba-to-support-windows-shadow-copy-on-ubuntu-18-04-15001c9580fc)


### pfSense
[Official instructions](https://docs.netgate.com/pfsense/en/latest/recipes/virtualize-proxmox-ve.html)


### Docker in LXC
Running Docker in LXC can be very handy, but it's not officially supported and may result in errors.
- If you have any issues, ensure that the LXC features `keyctl=1,nesting=1` are enabled.

Using OpenZFS < 2.2 results in errors of the form `overlayfs: upper fs does not support RENAME_WHITEOUT`.
[This will be fixed in OpenZFS 2.2](https://github.com/openzfs/zfs/issues/8648#issuecomment-1452448356)

Errors of the form `failed to register layer: unlinkat ... invalid argument` are caused by running Docker in LXC.
- [StackOverflow](https://stackoverflow.com/a/75270574)
- [Reddit](https://www.reddit.com/r/nginxproxymanager/comments/11n21lw/unable_to_pull_npm_docker_image_on_proxmox_ubuntu/)
- [Proxmox forums](https://forum.proxmox.com/threads/docker-failed-to-register-layer-applylayer-exit-status-1-stdout-stderr-unlinkat-var-log-apt-invalid-argument.119954/)

Increasing the UID and GID mapping ranges for the LXC container would probably fix the problem,
but the container cannot start if those are increased.

Default
```
lxc.idmap: u 0 100000 65536
lxc.idmap: g 0 100000 65536
```
Modified (does not work)
```
lxc.idmap: u 0 100000 1000000
lxc.idmap: g 0 100000 1000000
```

Workaround: [change from overlayfs2 to fuse-overlayfs](https://webdock.io/en/docs/how-guides/docker-guides/how-change-the-docker-storage-driver)
- You may also have to enable FUSE for the container in the LXC settings.


### Intel GPU Passthrough for Docker in LXC
- This is highly useful for e.g. Jellyfin and Plex media transcoding.
- In the LXC container
  - Run `getent group render video` and take a note of the group numbers.
    You will need them later.
- On the host
  - `apt install firmware-linux-nonfree intel-gpu-tools`
    - Be careful when running this command! If it would remove the Proxmox kernel,
      then replace `firmware-linux-nonfree` with `firmware-intel-graphics` in the command.
    - [The firmware is necessary for low-power encoding.](https://jellyfin.org/docs/general/post-install/transcoding/hardware-acceleration/intel/#configure-and-verify-lp-mode-on-linux)
  - Reboot the host.
  - If you have multiple GPUs, run `intel_gpu_top` and take note of the `/dev/dri/card*` path in the output.
    This is the card that you want to pass through.
  - Run `ls -l /dev/dri` to see which GPUs you have.
  - Edit `/etc/pve/lxc/<container_number>.conf` and add the following lines:
    - `dev0: /dev/dri/card0,gid=44`
    - `dev1: /dev/dri/renderD128,gid=108`
    - Replace `card0` with the card you saw in `intel_gpu_top`, and `renderD128` with the corresponding render device.
      (If you have several, you may have to use additional tools or guessing to find the correct one.)
      Replace `44` with the ID of the `video` group and `108` with the ID of the `render` group
      that you have in the LXC container.
  - Reboot the LXC container.
- In the LXC container
  - Run `ls -l /dev/dri` and ensure that the forwarded devices are visible
    and are owned by the `video` and `render` groups as on the host.
  - Add this section for the container(s) in your `docker-compose.yml`:
    ```
    devices:
      - /dev/dri/card1:/dev/dri/card1
      - /dev/dri/renderD128:/dev/dri/renderD128
    group_add:
      - "44"   # video
      - "108"  # render
    ```
  - (Re-)start the Docker containers.
- Jellyfin settings
  - Hardware acceleration: Intel Quicksync (QSV)
  - QSV device: `/dev/dri/renderD128` (or whatever you set previously)
  - Enable hardware decoding also for AV1 if your GPU supports it.
  - Enable low-power decoders
- Testing
  - Start a stream in Jellyfin and set the quality settings so that the video is transcoded.
  - Run `intel_gpu_top` on the host. You should see an ffmpeg process using the GPU.
- Debugging
  - If something is not working, run
    `apt install intel-gpu-tools intel-media-va-driver-non-free vainfo ` and then `vainfo`.
    You may have to run these as sudo.
    You should see a list of the supported profiles.
    - [The non-free driver variant is necessary for encoding.](https://wiki.debian.org/HardwareVideoAcceleration)


### Nvidia GPU Passthrough for Docker in LXC
- This is highly useful for e.g. Jellyfin and Plex media transcoding.
- Before starting, ensure that Nvidia has drivers for your GPU and kernel version.
  - [Nvidia driver 580 is the last to support GTX 1000 and Quadro Pxxx series (Pascal microarchitecture) and older GPUs.](https://www.techradar.com/pro/nvidia-drops-linux-590-driver-support-for-gtx-900-and-10-series-signaling-the-end-of-game-ready-updates-for-older-gpus)
    - [CUDA 13.0.2](https://developer.nvidia.com/cuda-13-0-2-download-archive) is the last version with this driver.
  - Nvidia driver 590 supports RTX 2000 and newer GPUs.
- On the host
  - Remove previous versions of the Nvidia driver:
    `apt purge "^cuda.*$" "^libnvidia.*$" "^nvidia.*$" && apt autoremove`
  - [Enable the contrib and non-free repositories](https://wiki.debian.org/NvidiaGraphicsDrivers)
  - [Enable the CUDA repository](https://developer.nvidia.com/cuda-downloads)
  - Run `apt update`
  - Install the drivers
    - If you have a [GPU supported by the open kernel module](https://github.com/NVIDIA/open-gpu-kernel-modules#compatible-gpus):
      `apt install nvidia-kernel-open nvidia-smi`
    - If not:
      `apt install cuda-drivers nvidia-smi`
      - If you have an old GPU that is not supported by the latest drivers, you can specify the version manually, e.g.
        `apt install cuda-drivers nvidia-driver-pinning-580`.
        You will likely have to leave `nvidia-smi` out of the command and install it manually later,
        because attempting to install it at this point would try to install the latest version,
        which would conflict with the driver version.
    - Be careful when installing! Attempting to install `firmware-misc-nonfree` may conflict with Proxmox!
  - Reboot
  - Test that the driver works using `nvidia-smi`. Take note of the driver version,
    as you will have to install exactly the same driver version inside the LXC container.
  - If `nvidia-smi` gives the error
    `NVIDIA-SMI has failed because it couldn't communicate with the NVIDIA driver. Make sure that the latest NVIDIA driver is installed and running.`.
    - If you are using Mortar, then please see `dmesg` whether there are errors like `Loading of module with unavailable key is rejected`.
      If yes, then you need to sign the Nvidia kernel modules with the Mortar Secure Boot keys.
      You can do this with
      [my Secure Boot DKMS script](https://github.com/AgenttiX/linux-scripts/blob/master/agx_scripts/security/secure_boot_dkms.py).
    - If you have had some different Nvidia packages installed,
      then please purge all Nvidia packages as instructed above, and start again.
      If this does not help, please see [this thread](https://forum.proxmox.com/threads/unable-to-load-nvidia-drivers-not-blacklisted.79034/).
      For me, purging and reinstalling all the packages was sufficient, but your experience may be different.
- If you are using LXC directly on top of e.g. Ubuntu instead of Proxmox, follow the
  [Ubuntu instructions](https://ubuntu.com/tutorials/gpu-data-processing-inside-lxd)
  based on `nvidia.runtime=true`. If you're using Proxmox, continue following these instructions instead.
- Set up the LXC container
  - Set up the LXC container as usually
  - Stop the container
  - On the host, edit `/etc/pve/lxc/<container_number>.conf` as instructed [here](https://jocke.no/2022/02/23/plex-gpu-transcoding-in-docker-on-lxc-on-proxmox/)
    - For me the numbers were 195, 503 and 511
    - Link also the `/dev/dri` and `/dev/fb0` as instructed
      [here](https://forum.proxmox.com/threads/gpu-passthrough-to-lxc-container.114106/)
  - Start the container
  - Install the same version of the Nvidia drivers as on the host, but without the kernel module, e.g.
    `apt install nvidia-driver-pinning-580 nvidia-utils-580 nvidia-headless-no-dkms-580 libnvidia-encode-580 libnvidia-decode-580`
    - Use exactly the same driver version as on the host.
    - The LXC container shares its kernel with the host, which already has the DKMS kernel module.
    - If you don't install the encoding and decoding libraries, FFmpeg will crash when attempting to transcode.
  - Test that the driver works using `nvidia-smi` in the container. You may have to reboot the container first.
- Once the driver works, lock the package versions so that automatic upgrades won't cause a version mismatch.
  Locking merely `nvidia-kernel-open-dkms` and `cuda-drivers` is not sufficient,
  as `apt` may still update their dependencies.
  Therefore, you also have to lock the dependencies that have the same version number as those packages.
  You can do this with my [`./install_cuda.sh --hold`](https://github.com/AgenttiX/linux-scripts/blob/master/agx_scripts/gpu/install_cuda.sh).
- Setup Docker
  - Install Docker
  - Install [NVIDIA container runtime](https://gitlab.com/nvidia/container-toolkit/container-toolkit/-/tree/main/cmd/nvidia-container-runtime)
  - Reboot the LXC container
  - Test that the GPU is visible in the container:
    ```sudo docker run --gpus all nvidia/cuda:13.1.0-base-ubuntu24.04 nvidia-smi``` (change the version tag to the latest available)
  - If you get an error about cgroups such as
    `nvidia-container-cli: mount error: failed to add device rules: unable to find any existing device filters attached to the cgroup: bpf_prog_query(BPF_CGROUP_DEVICE) failed: operation not permitted`,
    set `no-cgroups = true` in `/etc/nvidia-container-runtime/config.toml`. Sources:
    [1](https://www.reddit.com/r/Proxmox/comments/s0ud5y/comment/jl4lef2/),
    [2](https://forum.proxmox.com/threads/docker-is-unable-to-access-gpu-in-lxc-gpu-passthrough.125066/post-582866),
    [3](https://discuss.linuxcontainers.org/t/how-to-build-nvidia-docker-inside-lxd-lxc-container/17582/5)
- Follow the instructions for your Docker container, e.g.
  [Jellyfin](https://jellyfin.org/docs/general/post-install/transcoding/hardware-acceleration/nvidia/).
  - If nvidia-smi works in the container but transcoding crashes, check the FFmpeg logs in the Jellyfin dashboard.
    You may be missing some libraries in the LXC container,
    such as the `libnvidia-encode` and `libnvidia-decode` mentioned above.


### Proxmox upgrades
- Ensure that you have access to the host either physically or via IPMI in the case anything goes wrong
- Backup all VMs
- Backup the host
- Unhold any held packages: `sudo apt-mark unhold $(apt-mark showhold)`
- Update the current Proxmox: `sudo apt update && sudo apt dist-upgrade`
- Reboot
- Follow the version-specific upgrade instructions
  - [7 to 8](https://pve.proxmox.com/wiki/Upgrade_from_7_to_8)
  - [8 to 9](https://pve.proxmox.com/wiki/Upgrade_from_8_to_9)
- Run `mortar-compilesigninstall` to ensure that the Mortar boot image will be generated successfully
  - This is important, and failure to do this before the first reboot may result in having to reinstall Mortar!
- Reboot
- Update other repositories for e.g. CUDA


#### Possible issues when upgrading
- `Could not locate EFISTUBFILE at /usr/lib/systemd/boot/efi/linuxx64.efi.stub`
  - Fix: [`sudo apt install systemd-boot-efi`](https://askubuntu.com/a/1538527)
- `postconf: fatal: open /etc/postfix/main.cf: No such file or directory`
  - Fix: [`sudo touch /etc/postfix/main.cf`](https://forum.proxmox.com/threads/post-upgrade-8-9-postfix-issue.175801/post-815881)
