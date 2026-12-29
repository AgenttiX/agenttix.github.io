---
layout: default
title: Hardware
---

# Hardware

## Setting up a new computer
- Start downloading the installer(s) for the operating system(s) you're going to install, as the download can take a while.
- Unbox the parts.
  - Take a video of the unboxing so that you have proof if anything is missing.
- Take pictures of the serial numbers for later warranty registration.
  - Also take a picture of the PSID (Physical Security ID) codes of the SSDs in the case you need to reset them later.
- Build the computer.
  - If the computer is pre-built, remove supportive covers from within the computer.
- Update UEFI/BIOS and firmware as much as you can before installing the operating system.
- Reset the UEFI/BIOS default settings template to factory defaults.
  - In other words, ensure that applying default settings actually applies the factory defaults and not a
    previously set custom configuration.
  - This is "Default Setup" in HP UEFI/BIOS.
- Reset UEFI/BIOS to default settings.
  - Reset the TPM.
  - Reset the Secure Boot keys.
- Set the UEFI/BIOS settings.
  - Protect the UEFI/BIOS settings with a password.
    Store it in a safe place, as resetting a forgotten UEFI/BIOS password can be difficult.
  - Do not overclock yet.
- Run a RAM test such as [Memtest86+](https://www.memtest.org/).
- Boot the computer from a Linux USB drive, e.g. Ubuntu
  - If the NVMe SSDs have been used before, wipe them using
    [`nvme sanitize`](https://wiki.archlinux.org/title/Solid_state_drive/Memory_cell_clearing#NVMe_drive).
  - On modern systems, configure HDDs and NVMe SSDs to use 4K LBA.
    This is known as [Advanced Format](https://en.wikipedia.org/wiki/Advanced_Format)
    and is supported on Windows 8 &rarr;, Windows Server 2012 &rarr; and Linux 2.6.31 &rarr;.
    (As a matter of personal opinion, I'd do this for PCIe 4.0 NVMe SSDs and newer.)
    [It should provide a performance boost](https://unix.stackexchange.com/questions/761398/are-there-any-benefits-in-setting-a-hdds-logical-sector-size-to-4kn), but
    [on some older SSDs it can result in a performance drop instead](https://forums.sandisk.com/t/sn550-why-it-uses-512b-sector-instead-of-4096/265472/3).
    - For HDDs, you can use [`hdparm`](https://wiki.archlinux.org/title/Advanced_Format#Advanced_Format_hard_disk_drives).
    - For NVMe SSDs, you can use [`nvme format`](https://wiki.archlinux.org/title/Advanced_Format#NVMe_solid_state_drives).
  - Run SMART tests on the SSDs and [badblocks](https://wiki.archlinux.org/title/badblocks) on the HDDs.
- [Install Windows](./windows.md) (if needed).
- [Install Linux](./linux.md) (if needed).
- Update UEFI/BIOS and firmware (if not already updated).
- Configure Intel ME (or other manufacturer-provided management tool).
  - Unconfigure ME to reset it to its default settings.
  - Set a password even if you're not going to use ME.
    [Not changing the default password is a security risk.](https://threatpost.com/intel-amt-loophole-allows-hackers-to-gain-control-of-some-pcs-in-under-a-minute/129408/)
    - Disable remote access to the ME console if you're not going to use it.
- Run stress testing such as
  [Prime95](https://www.mersenne.org/download/) and
  [Furmark](https://geeks3d.com/furmark/).
- Install software e.g. by using my [installer script](https://github.com/AgenttiX/windows-scripts).
- Register the warranties.
- Set up automated backups.
- Use the computer for a few days or weeks to see that it's stable.
- Overclock (if you want to).


## Disposing of a computer
- Take screenshots and pictures of:
  - Windows activation status
  - Hardware specifications
  - Possibly also the results of some performance benchmarks
- Back up all important data from the computer
  - You can use [my backup scripts](https://github.com/AgenttiX/windows-scripts/tree/master/Backup) for this.
- Wipe storage devices
  - You can use my scripts for this.
    There are direct download links available on the [agx.fi front page](https://agx.fi/)
    so that they are easily available when booting from a USB flash drive.
    Remember to use the correct script depending on the type of the storage device (HDD / SATA SSD / NVMe SSD).
    Take a screenshot of the output of the script as proof that the storage devices work.
  - If my scripts don't work,
    I recommend using manufacturer-provided software if there is a bootable version available.
  - If no manufacturer-provided software is available,
    I recommend booting the computer from a Linux USB drive and using `badblocks` to wipe the storage devices.
    This also provides a report that the drive works.
    Remember to take a screenshot of the badblocks output and especially the last line, which should read
    `Pass completed, 0 bad blocks found. (0/0/0 errors)`.
    Another option is to use [DBAN](https://dban.org/).
- Reset firmware
  - UEFI/BIOS settings
  - TPM
  - Custom Secure Boot keys (if configured)
  - Intel ME (if configurable)
    - If the option to reset ME is not available in the UEFI/BIOS settings,
      you may have to press Ctrl+P during the boot process, usually right after the BIOS startup screen.
- Try to sell the computer or to give it away on e.g. Tori.fi.
  You may be surprised on how many people are interested in old computers!
  If no one is interested in the computer, then you can take it to an electronics recycling point.


## Websites & YouTube channels
- [Gamers Nexus](https://gamersnexus.net/):
  [YouTube](https://www.youtube.com/gamersnexus)
- Linus Tech Tips:
  [YouTube](https://www.youtube.com/user/LinusTechTips),
  [Floatplane](https://www.floatplane.com/channel/linustechtips),
  [Forum](https://linustechtips.com/)
- [Phoronix](https://www.phoronix.com/)


## Personal / familiar IT hardware
[Geekbench results](https://browser.geekbench.com/user/AgenttiX)


### agx-z2e
This is my primary desktop computer.
- Motherboard: [ASUS Zenith II Extreme](https://rog.asus.com/motherboards/rog-zenith/rog-zenith-ii-extreme-model/)
  - Asus TPM-M R2.0 (90MC03W0-M0XBN1)
- CPU: [AMD Ryzen Threadripper 3970X (100-100000011WOF)](https://en.wikipedia.org/wiki/Zen_2#3000_series_(Matisse)),
  [PassMark](https://www.cpubenchmark.net/cpu.php?cpu=AMD+Ryzen+Threadripper+3970X&id=3623)
- RAM: 8x 16 GB = 128 GB
  [Kingston DDR4 2666 MHz ECC UDIMM (KSM26ED8/16ME)](https://www.kingston.com/datasheets/KSM26ED8_16ME.pdf)
- GPU
  - [NVIDIA RTX 3090](https://www.nvidia.com/en-us/geforce/graphics-cards/30-series/rtx-3090-3090ti/):
    [TechPowerUp](https://www.techpowerup.com/gpu-specs/geforce-rtx-3090.c3622),
    [Wikipedia](https://en.wikipedia.org/wiki/GeForce_RTX_30_series#Desktop),
    [Ebay](https://www.ebay.com/itm/236657006579)
    - 24 GB GDDR6X
    - FP64: 556.0 GFLOPS (1/64 of FP32)
  - PowerColor Radeon VII (AXVII-16GBHBM2-3DH):
    [TechPowerUp](https://www.techpowerup.com/gpu-specs/powercolor-radeon-vii.b6665),
    [Wikipedia](https://en.wikipedia.org/wiki/Radeon_RX_Vega_series#Radeon_VII_branded_discrete_graphics)
    - 16 GB HBM2
    - FP64: 3.360 TFLOPS (1/4 of FP32)
    - [No longer compatible with the latest ROCm](https://web.archive.org/web/20260305003213/https://github.com/ROCm/ROCm/discussions/3893)
    - The last ROCm version to fully support Radeon VII is 6.0.0.
      It's deprecated for 6.0.2 - 6.3.3 and not supported for 6.4.0 &rarr;.
    - Therefore, [ROCm 6.3.3](https://rocm.docs.amd.com/en/docs-6.3.3/)
      is the last version with some Radeon VII compatibility.
      - This release
        [supports](https://rocm.docs.amd.com/projects/install-on-linux/en/docs-6.3.3/reference/system-requirements.html)
        Ubuntu 24.04.2 with the 6.8 and 6.11 kernels, and Debian 12 with the 6.1 kernel.
    - Support for newer Linux distributions and kernel versions is possible by installing ROCm in a Docker container.
      See [my AI server configs](https://github.com/AgenttiX/agx-ai) for details.
    - Used for ROCm and virtual machines
  - NVIDIA GTX Titan:
    [TechPowerUp](https://www.techpowerup.com/gpu-specs/geforce-gtx-titan.c1996),
    [Wikipedia](https://en.wikipedia.org/wiki/GeForce_700_series#GeForce_700_(7xx)_series)
    - 6 GB GDDR5
    - FP64: 1.570 TFLOPS (1/3 of FP32)
    - Last supported driver: 580
    - From my old desktop
    - For virtual machines
- SSD: [WD Red SN700 4TB (WDS400T1R0C-68BDK0)](https://www.sandisk.com/en-ie/products/ssd/internal-ssd/wd-red-sn700-nvme-ssd?sku=WDS400T1R0C-68BDK0):
  [TechPowerUp](https://www.techpowerup.com/ssd-specs/western-digital-red-sn700-4-tb.d1621),
  [hinta.fi](https://hinta.fi/3051696/western-digital-red-wd-red-sn700-nvme),
  [Amazon.de](https://www.amazon.de/-/en/Western-Digital-SN700-NVMe-PCIe/dp/B09H1M6ZRT)
  - PCIe 3.0 x4 NVMe M.2 2280
- PSU: [Corsair AX1600i 1600 W (CP-9020087-EU)](https://www.corsair.com/eu/en/p/psu/cp-9020087-eu/ax1600i-digital-atx-power-supply-1600-watt-fully-modular-psu-eu-cp-9020087-eu):
  [hinta.fi](https://hinta.fi/1367212/corsair-ax-series-ax1600i)
  - Reviews: [KitGuru](https://www.kitguru.net/components/power-supplies/zardon/corsair-ax1600i-digital-power-supply-review/)
  - The first consumer PSU with GaN transistors
  - 80 Plus Titanium
  - Silent up to 640 W load
  - In multi-rail mode, the +12V rail is split into 12 separate +12V rails, each with a default OCP of 40 A.
    Therefore, each PCIe power connector has its own voltage rail.
    [It does not matter, which ports on the PSU you use for PCIe and which for the CPU.](https://www.reddit.com/r/pcmasterrace/comments/etom3d/on_the_corsair_ax1600i_the_cpu_and_pcie_power/)
  - PCIe [12VHPWR](https://en.wikipedia.org/wiki/12VHPWR) power cable (future update when I'll update the GPU)
    - Straight: [Corsair](https://www.corsair.com/eu/en/p/pc-components-accessories/cp-8920423/elite-premium-individually-sleeved-2x-8-pin-to-pcie-12v-2x6-600w-cable-type-4-black-cp-8920423)
      - [Elite Premium is a newer cable version than Premium](https://www.reddit.com/r/Corsair/comments/1pb23ha/what_is_the_difference_between_these_12v2x6/)
    - 90 degree angle:
      [Corsair](https://www.corsair.com/us/en/p/pc-components-accessories/cp-8920423/elite-premium-individually-sleeved-2x-8-pin-to-pcie-12v-2x6-600w-cable-type-4-black-cp-8920423),
      [hinta.fi](https://hinta.fi/5061317/corsair-cp-8920347)
- Case: [Phanteks Enthoo 719 Tempered Glass (PH-ES719LTG-DBK01)](https://phanteks.com/product/enthoo-719/)
  - I had to modify the case a bit with a Dremel to fit the side 480 mm radiator
- Water cooling
  - Pumps
    - [EK-Waterblocks EK-Quantum Kinetic TBE 300 D5 PWM D-RGB pump + reservoir](https://www.ekwb.com/shop/ek-quantum-kinetic-tbe-300-d5-pwm-d-rgb-plexi) (3831109818480)
      - PWM duty cycle: 20 - 100 %
    - [EK-Waterblocks EK-XTOP Revo D5 RGB PWM pump](https://www.ekwb.com/shop/ek-xtop-revo-d5-pwm-plexi-incl-pump) (3830046995704)
      - PWM duty cycle: 20 - 100 %
    - [EK-Waterblocks EK-UNI Pump Bracket (120) (3830046997982)](https://www.ekwb.com/shop/ek-uni-pump-bracket-120mm-fan)
    - [EK-Waterblocks EK-UNI Pump Bracket (120) Vertical (3830046997999)](https://www.ekwb.com/shop/ek-uni-pump-bracket-120mm-fan-vertical)
  - Fans
    - 14x [Corsair ML120 PRO RGB fans](https://www.corsair.com/us/en/p/case-fans/co-9050076-ww/ml120-pro-rgb-led-120mm-pwm-premium-magnetic-levitation-fan-3-fan-pack-with-lighting-node-pro-co-9050076-ww) (3-pack: CO-9050076-WW)
      - 400 - 1600 RPM PWM
    - 1x [Corsair ML140 PRO RGB fan](https://www.corsair.com/us/en/p/case-fans/co-9050077-ww/ml140-pro-rgb-led-140mm-pwm-premium-magnetic-levitation-fan-single-pack-co-9050077-ww) (CO-9050077-WW)
      - 400 - 1200 RPM PWM
  - Radiators
    - 2x [Alphacool NexXxoS ST30 Full Copper 480mm V.2 (AT1015508)](https://web.archive.org/web/20250418061003/https://shop.alphacool.com/en/shop/radiators/480mm/rad-alphacool-nexxxos-st30-full-copper-480mm-radiator-v.2-pht-eol)
    - 2x [Alphacool NexXxoS ST30 Full Copper 360mm V.2 (AT1015507)](https://web.archive.org/web/20260114174111/https://shop.alphacool.com/en/shop/radiators/360mm/rad-alphacool-nexxxos-st30-full-copper-360mm-radiator-v.2-pht-eol)
  - CPU block: [EK-Waterblocks EK-Quantum Momentum ROG Zenith II Extreme D-RGB (3831109823965)](https://www.ekwb.com/shop/ek-quantum-momentum-rog-zenith-ii-extreme-d-rgb-plexi)
  - RAM cooling
    - 4x2 [Alphacool D-RAM watercooling module (AT1011209)](https://shop.alphacool.com/en/shop/ram-cooler/17268-alphacool-d-ram-module-for-alphacool-d-ram-cooler-black-2-pieces)
    - 2x [Alphacool Aurora Plexi X4 waterblock (AT1017316)](https://shop.alphacool.com/en/shop/ram-cooler/war-alphacool-aurora-acryl-x4-d-ram-water-cooler)
  - GPU blocks
    - Radeon VII
      - [EK-Waterblocks EK-Vector Radeon VII RGB - Nickel + Plexi waterblock (3831109816158)](https://www.ekwb.com/shop/ek-quantum-vector-radeon-vii-rgb-nickel-plexi)
      - EK-Waterblocks EK-Vector Radeon VII Backplate (3831109816721)
    - Nvidia GTX Titan
      - Some random waterblock from Tori.fi


#### CPU thermal monitoring
- [Zenpower3](https://github.com/AliEmreSenel/zenpower3)
  - The old [Zenpower](https://github.com/ocerman/zenpower) is
    [not compatible with Linux >= 6.14](https://github.com/ocerman/zenpower/issues/50)


#### Dual-GPU configuration
GPU drivers can be disabled for the current boot only by adding
`modprobe.blacklist=amdgpu` or `modprobe.blacklist=nvidia` to the kernel boot parameters in GRUB.

To configure the GPU drivers permanently, set these lines accordingly in a .conf file in `/etc/modprobe.d`.
```
# Enable or disable the driver entirely.
# This should not be necessary unless you are debugging issues.
blacklist amdgpu
blacklist nvidia

# Enable or disable the GPU from becoming a display device
# modeset = enable KMS, which is setting the display resolution already in the kernel
# dc = enable display core
options amdgpu modeset=0 dc=0
# The NVIDIA driver already configures this in /etc/modprobe.d/nvidia-graphics-drivers-kms.conf
options nvidia-drm modeset=1
```


#### Sensor configuration
`sudo sensors-detect` and `sensors` work with these settings:
- Embedded sensors: yes
  - AMD Family 17h thermal sensors: k10temp
  - This is already handled by zenpower, and the `k10temp` module should therefore not be loaded.
- Super I/O: yes
  - Nuvoton NCT6798D Super IO Sensors: nct6775
  - The `nct6775` driver accesses the motherboard's NCT6798D Super I/O chip directly through I/O ports 0x295–0x296.
    The BIOS doesn’t reserve these ports through ACPI, so there is no resource conflict and no need for `acpi_enforce_resources=lax`.
    `asus-ec-sensors` and `eeepc-wmi` are loaded automatically.
    `eeepc-wmi` reads the CPU fan speed through a BIOS WMI method.
    If that BIOS code also accesses the NCT6798D (unconfirmed), it doesn’t coordinate with the kernel driver,
    so simultaneous reads could rarely produce a single invalid reading.
    If the OS controlled the fans, a PWM write could also go to the wrong register.
    `asus-ec-sensors` reads the embedded controller using the firmware’s ACPI lock, so it isn’t affected.
    By default, the fan curves are configured in the BIOS and run in the chip itself, and Kubuntu doesn't configure OS fan control by default, so the only realistic effect is an occasional glitched value that’s gone on the next refresh.
    If you enable PWM control in the OS, then there is a risk of a race condition causing wrong PWM values to be set.
- IPMI: yes
  - Nothing found
- ISA I/O: yes
  - Nothing found
- I2C/SMBus: yes
  - Synopsys DesignWare I2C adapter (i2c-0): NO (IMPORTANT!)
    - Answering yes to this will make the NVMe SSD read-only, and result in `sensors` reporting for `nvme-pci-2100`:
      ```
      ERROR: Can't get value of subfeature temp1_input: I/O error
      ERROR: Can't get value of subfeature temp1_alarm: I/O error
      ERROR: Can't get value of subfeature temp1_min: I/O error
      ERROR: Can't get value of subfeature temp1_max: I/O error
      ```
  - NVIDIA i2c adapter 1 at 1:00.0 (i2c-1): yes
  - NVIDIA i2c adapter 5 at 1:00.0 (i2c-2): yes
  - NVIDIA i2c adapter 6 at 1:00.0 (i2c-3): yes
  - NVIDIA i2c adapter 7 at 1:00.0 (i2c-4): yes
  - NVIDIA i2c adapter 8 at 1:00.0 (i2c-5): yes
  - SMBus PIIX4 adapter port 0 at 0b00 (i2c-6): yes
  - SMBus PIIX4 adapter port 2 at 0b00 (i2c-7): yes
    - `Handled by driver `jc42' (already loaded), chip type `jc42'`
      - These are the JEDEC JC-42.4 temperature sensors on the DDR4 DIMMs
    - `Handled by driver `ee1004' (already loaded), chip type `ee1004' (note: this is probably NOT a sensor chip!)`
  - SMBus PIIX4 adapter port 1 at 0b20 (i2c-8)
    - Dallas Semiconductor DS75: yes, `(confidence 3, driver `lm75')`
    - This is a false positive for the RTX 3090, and should not be enabled.
      Starting the `lm75` driver would write to register 1, which would write into the GPU's management interface.
  - AMDGPU SMU 0 (i2c-9): yes
  - AMDGPU DM i2c hw bus 0 (i2c-10): yes
  - AMDGPU DM i2c hw bus 1 (i2c-11): yes
  - AMDGPU DM i2c hw bus 2 (i2c-12): yes
  - AMDGPU DM i2c hw bus 3 (i2c-13): yes
  - AMDGPU DM aux hw bus 0 (i2c-14): yes
  - AMDGPU DM aux hw bus 1 (i2c-15): yes
  - AMDGPU DM aux hw bus 2 (i2c-16): yes

With these settings, `sensors` shows these devices:
```
amdgpu-pci-4f00
asusec-isa-000a
enp68s0-pci-4400
hidpp_battery_0-hid-3-e
iwlwifi_1-virtual-0
jc42-i2c-6-1a
jc42-i2c-6-1b
jc42-i2c-6-1c
jc42-i2c-6-1d
jc42-i2c-6-1e
jc42-i2c-6-1f
jc42-i2c-6-18
jc42-i2c-6-19
nvme-pci-2100
zenpower-pci-00c3
```


#### Issues
- [BIOS 1603 is buggy and 1502 is more stable](https://rog-forum.asus.com/t5/zenith-extreme-x399-e/zenith-ii-extreme-alpha-instability-and-restarts-with-bios-1603/m-p/895749/highlight/true#M4540)
- [On Kubuntu 26.04, KDE window manager restarts spontaneously after the computer has been on for a while](https://bugs.kde.org/show_bug.cgi?id=523384)
  - This is a bug in KWin 6.6 when used with Nvidia driver > 595.
    [Linux 6.19 introduced the DRM Color Pipeline API](https://www.phoronix.com/news/Linux-6.19-Graphics-Drivers),
    and support for it was implemented in
    [KWin 6.6](https://www.phoronix.com/news/Plasma-6.6-Per-DRM-Plane-Color) and
    [Nvidia driver > 595](https://www.phoronix.com/news/NVIDIA-Preview-DRM-Color-Pipe).
    However, the compatibility between KWin 6.6 and the Nvidia implementation is buggy, resulting in a KWin crash.
    This is fixed in KWin 6.6.6 and 6.7.1.
  - As a workaround, you can set `options nvidia-drm color_pipeline=0` in `/etc/modprobe.d/`.


##### ACPI bugs
During early boot, lots of the errors below are produced `dmesg`.
This issue has been reported on
[ASUS Forums](https://rog-forum.asus.com/t5/zenith-extreme-x399-e/zenith-ii-extreme-linux-amp-bios-bug/td-p/888074).

Error 1. Only the "SB..." code changes.
```
ACPI BIOS Error (bug): Failure creating named object [\_SB.I2CA.WT1A], AE_ALREADY_EXISTS (20250404/dswload2-326)
ACPI Error: AE_ALREADY_EXISTS, During name lookup/catalog (20250404/psobject-220)
ACPI: Skipping parse of AML opcode: Device (0x5B82)
```

Error 2
```
ACPI BIOS Error (bug): AE_AML_PACKAGE_LIMIT, Index (0x000000007) is beyond end of object (length 0x6) (20250404/exoparg2-393)

No Local Variables are initialized for Method [_PLD]

No Arguments are initialized for method [_PLD]

ACPI Error: Aborting method \_SB.S0D2.D2A0.BYUP.BYD8.XHC1.RHUB.PRT6._PLD due to previous error (AE_AML_PACKAGE_LIMIT) (20250404/psparse-529)
```


##### Xid 79 / ACPI 15 GPU crash
This issue appeared spontaneously after years of use with my RTX 3070,
and it disappeared when I upgraded to the RTX 3090.
The RTX 3070 has been working well in my [agx-h12](#agx-h12) server since.
Therefore, the issue may have been due to a degradation of signal quality over time,
which became apparent only because of the PCB trace length and complexity of the TRX40 motherboard.

This is a common issue on TRX40 motherboards.
Sometimes during uneven load, the computer crashes and the monitors go black.
This issue occurs on both Windows and Linux.
(For me, Subnautica is the game that most often triggers it.)
- Reports of the issue with TRX40 motherboards
  - [Reddit](https://www.reddit.com/r/AMDHelp/comments/w7dhoz/let_the_games_begin_the_infamous_acpi_15/)
  - [ASUS forums](https://rog-forum.asus.com/t5/zenith-extreme-x399-e/let-the-games-begin-the-infamous-acpi-15-application-popup-error/td-p/914022)
  - [Kernel.org Bugzilla](https://bugzilla.kernel.org/show_bug.cgi?id=215101)
  - [MSI forums](https://forum-en.msi.com/index.php?threads/msi-creator-trx40-error-56-acpi-15-crashes.345081/)
  - [Level1Techs forums](https://forum.level1techs.com/t/amd-threadripper-3970x-under-heavy-avx2-load-defective-design-no-but-there-is-an-issue/153883/100)
- Reports of the issue with TR4 motherboards
  - [ASUS forums](https://rog-forum.asus.com/t5/zenith-extreme-x399-e/freezing-computer-if-left-overnight/td-p/761900)
  - [Microsoft forums](https://learn.microsoft.com/en-us/answers/questions/4097298/windows-10-11-full-system-crash)
  - [Reddit](https://www.reddit.com/r/techsupport/comments/13pp771/amd_threadripper_mysterious_bsod_event_id_56_acp/)
  - [Reddit](https://www.reddit.com/r/techsupport/comments/18wsmvt/pc_crashes_amds_acpi_15_error/)
  - [ASRock forums](https://forum.asrock.com/forum_posts.asp?TID=8082&title=acpi-15-event-error-and-kernelpower-41-error)

On Kubuntu, `journalctl` reports these errors:
```
Xid (PCI:0000:01:00): 79, GPU has fallen off the bus.
GPU 0000:01:00.0: GPU has fallen off the bus.
krcRcAndNotifyAllChannels_IMPL: RC all channels for critical error 79.
_threadNodeCheckTimeout: API_GPU_ATTACHED_SANITY_CHECK failed!
```

On Windows, the issue creates three events in the Windows Event Viewer
with the title "Event 56, Application Popup" and this description:
```
The description for Event ID 56 from source Application Popup cannot be found. Either the component that raises this event is not installed on your local computer or the installation is corrupted. You can install or repair the component on the local computer.

If the event originated on another computer, the display information had to be saved with the event.

The following information was included with the event:

ACPI
15

The message resource is present but the message was not found in the message table
```

Event details:
```
<Event xmlns="http://schemas.microsoft.com/win/2004/08/events/event">
  <System>
    <Provider Name="Application Popup" Guid="{47bfa2b7-bd54-4fac-b70b-29021084ca8f}" EventSourceName="Application Popup" />
    <EventID Qualifiers="49156">56</EventID>
    <Version>0</Version>
    <Level>2</Level>
    <Task>0</Task>
    <Opcode>0</Opcode>
    <Keywords>0x80000000000000</Keywords>
    <TimeCreated SystemTime="2026-01-08T16:10:25.6028441Z" />
    <EventRecordID>12874</EventRecordID>
    <Correlation />
    <Execution ProcessID="4" ThreadID="992" />
    <Channel>System</Channel>
    <Computer>agx-z2e-win</Computer>
    <Security />
  </System>
  <EventData>
    <Data />
    <Data>ACPI</Data>
    <Data>15</Data>
    <Binary>000000000300280000000000380004C000000000380004C000000000000000000000000000000000</Binary>
  </EventData>
</Event>
```
After these events, the event log contains a critical "Event 41, Kernel-Power".

Things that I have tried to fix the issue, but which did not help:
- Update BIOS to 2402 (2025-10-21)
- Clear CMOS
- Restore default BIOS settings
- Update both operating systems and GPU drivers
- Physical fixes
  - Re-seat the GPU in its PCIe socket
  - Reconnect GPU power cables
  - Reconnect all power cables on the PSU
- Force PCIe 3.0 mode in BIOS for the GPU PCIe slot
- Disable these in BIOS
  - ASPM
    - These settings seem to have an effect only on the ASMedia controllers, though.)
  - Global C-state control
  - IOMMU
  - Resizable BAR
  - SR-IOV
- Set kernel parameter `pcie_aspm=off`

[Setting these voltages may help](https://www.reddit.com/r/AMDHelp/comments/w7dhoz/comment/iknlkj0/)
- VDDSOC: 1.05 V
- VDDG CCD: 0.95 V
- VDDG IOD: 0.95 V
- 1.00V SB: 1.0 V
- 1.8V PLL: 1.8 V


#### USB ports

| Ports           | PCIe bus                    | IOMMU group | Name                                          |
| --------------- | --------------------------- | ----------- |-----------------------------------------------|
| SP_USB10        |                             |             | Chipset &rarr; USB 2.0 header (dual device)   |
| USB_E910        |                             |             | Chipset &rarr; USB 2.0 header (single device) |
| USB32G1_1,2,3,4 | 0000:49:00.3                | 55          |                                               |
| U32G1_E56       |                             |             | Chipset &rarr; header                         |
| U32G1_E78       |                             |             | Chipset &rarr; header                         |
| USB32G2_1,2     | 0000:05:00.3                | 18          | CPU &rarr; back                               |
| USB32G2_3,4     | 0000:24:00.3                | 35          | CPU &rarr; back                               |
| USB32G2_5       | 0000:49:00.3                | 55          | Chipset &rarr; header                         |
| USB32G2_6       |                             |             | Chipset &rarr; header                         |
| USB32G2_7,9     | 0000:42:08.0                | 55          | Chipset &rarr; back                           |
| U32G2_C8        | 0000:49:00.1                | 55          | Chipset &rarr; back                           |
| U32G2X2_EC1     | 0000:22:00.0 / 0000:49:00.3 | 31 / 55     | CPU &rarr; back                               |

The USB controllers are in the IOMMU groups 18, 31, 35 and 55.
This table does not yet include the front panel and USB-c ports.
A good way to find out the values above is to connect a device and run `sudo lshw -html > lshw.html`.


#### BIOS settings
Please remember to update your BIOS before changing these settings.
You can do this in the BIOS settings at *Tool &rarr; Asus EZ Flash 3 Utility*.


##### Ai Tweaker
These settings are specific to your CPU and RAM.
Don't set these until you have first safely installed your OS and run some stress tests to ensure stability.
- [Overclocking guide](https://www.techpowerup.com/review/amd-ryzen-threadripper-3000-overclocking-deep-dive-asus-rog-zenith-ii-extreme/)
- [DRAM Calculator for Ryzen](https://www.techpowerup.com/download/ryzen-dram-calculator/)

- Ai Overclock Tuner: Default
- Performance Enhancer: Auto
- **Memory Frequency: DDR4-3466 MHz**
  - The maximum RAM frequency that does not require FCLK overclocking
    or 2:1 RAM vs. Infinity fabric clock configuration is 3600 MHz
- FCLK Frequency: Auto
- Core Performance Boost: Auto
- CPU Core Ratio: Auto
  - CPU Core Ratio (Per CCX): Auto
- EPU Power Saving Mode: Disabled
- TPU: Keep Current Settings
- Performance Bias: Auto
- Precision Boost Overdrive
  - Precision Boost Overdrive: Auto
  - Precision Boost Overdrive Scalar: Auto
  - Max CPU Boost Clock Override: Auto
  - Platform Thermal Throttle Limit: Auto
- DRAM Timing Control
  - **DRAM CAS# Latency: 20**
  - **Leave the rest at auto**
  - Trcdrd: Auto
  - Trcdwr: Auto
  - DRAM RAS# PRE Time: Auto
  - DRAM RAS# ACT Time: Auto
  - Trc: Auto
  - TrrdS: Auto
  - TrrdL: Auto
  - Tfaw: Auto
  - TwtrS: Auto
  - TwtrL: Auto
  - Twr: Auto
  - Trcpage: Auto
  - TrdrdScl: Auto
  - TwrwrScl: Auto
  - Trfc: Auto
  - Trfc2: Auto
  - Trfc4: Auto
  - Trtp: Auto
  - Trdwr: Auto
  - Twrrd: Auto
  - TwrwrSc: Auto
  - TwrwrSd: Auto
  - TwrwrDd: Auto
  - TrdrdSc: Auto
  - TrdrdSd: Auto
  - TrdrdDd: Auto
  - Tcke: Auto
  - ProcODT: Auto
  - Gear Down Mode: Auto
  - Power Down Enable: Auto
  - RttNom: Auto
  - RttWr: Auto
  - RttPark: Auto
  - memAddrCmdSetup: Auto
  - MemCsOdtSetup: Auto
  - MemCkeSetup: Auto
  - MemCadBusClkDrvStren: Auto
  - MemCadBusAddrCmdDrvStren: Auto
  - MemCadBusCsOdtDrvStren: Auto
  - MemCadBusCkeDrvStren: Auto
  - Mem Over Clock Fail Count: Auto
- External Digi+ Power Control
  - **Leave all at defaults**
  - VRM Initialization Check: Enabled
  - Voltage Monitor: Die Sense
  - CPU Load-line Calibration: Auto
  - CPU Current Capability: Auto
  - CPU VRM Switching Frequency: Auto
  - VRM Spread Spectrum: Auto
  - CPU Power Duty Control: T.Probe
  - CPU Power Phase Control: Auto
  - CPU Power Thermal Control: 120
  - VDDSOC Load-line Calibration: Auto
  - VDDSOC Current Capability: Auto
  - VDDSOC Switching Frequency: Auto
  - VDDSOC Power Thermal Control: 120
  - DRAM Power Phase Control(CHA, CHB): Extreme
  - DRAM Power Phase Control(CHC, CHD): Extreme
  - DRAM Switching Frequency(CHA, CHB): Auto
  - DRAM Switching Frequency(CHC, CHD): Auto
- Tweaker's Paradise
  - **Leave all on auto unless you have issues**
  - SB Clock Spread Spectrum: Auto
  - VTTDDR AB Voltage: Auto
  - VTTDDR CD Voltage: Auto
  - DRAM CTRL REF Voltage on CHA: Auto
  - DRAM CTRL REF Voltage on CHB: Auto
  - DRAM CTRL REF Voltage on CHC: Auto
  - DRAM CTRL REF Voltage on CHD: Auto
  - 1.8V Standby Voltage: Auto
  - CPU 3.3v AUX: Auto
  - 1.2V SB Voltage: Auto
  - DRAM R1 Tune: Auto
  - DRAM R2 Tune: Auto
  - DRAM R3 Tune: Auto
  - DRAM R4 Tune: Auto
  - PCIE Tune R1: Auto
  - PCIE Tune R2: Auto
  - PCIE Tune R3: Auto
  - PLL Tune R1: Auto
  - PLL Tune R2: Auto
  - PLL reference voltage: Auto
  - PLL reference voltage 2: Auto
  - Sense MI Skew: Auto
  - Sense MI Offset: Auto
  - Promontory presence: Auto
  - Clock Amplitude: Auto
  - **CLDO VDDP voltage: Auto**
    - Memory controller voltage
    - CLDO = Chip [low-dropout regulator](https://en.wikipedia.org/wiki/Low-dropout_regulator)
    - This setting looks greyed out, but you can still type the value.
    - If you have issues with PCIe devices, you can try setting this to 950 mV.
  - Mem P-State: Auto
- CPU Core Voltage: Auto
- **CPU SOC Voltage: Manual**
  - I/O die voltage
  - **VDDSOC Voltage Override: 1.05 V**
    - Safe maximum: 1.2 V
- DRAM AB Voltage: 1.25 V
  - Default: 1.2 V
  - Default for many XMP kits: 1.35 V
  - Safe maximum: 1.4 V (if you have proper cooling)
- DRAM CD Voltage: 1.25 V
  - Set the same as for DRAM AB Voltage
- **VDDG CCD Voltage Control: 0.95 V**
  - CCD Infinity Fabric voltage
  - This must be smaller than VDD_SOC
  - Safe maximum: 1.05 V
- **VDDG IOD Voltage Control: 0.95 V**
  - I/O die Infinity Fabric voltage
  - Important for PCIe stability
  - This must be smaller than VDD_SOC
  - Safe maximum: 1.1 V
- **1.00V SB Voltage: 1.0 V**
- **1.8V PLL Voltage: 1.8 V**


##### Advanced
- Trusted Computing
  - Security Device Support: Enable
  - SHA-1 PCR Bank: Enabled
  - SHA256 PCR Bank: Enabled
  - Pending operation: None (Unless you want to reset the TPM)
  - Platform Hierarchy: Enabled
  - Storage Hierarchy: Enabled
  - Endorsement Hierarchy: Enabled
  - TPM2.0 UEFI Spec Version: TCG_2
  - Physical Presence Spec Version: 1.3
- AMD fTPM configuration
  - TPM Device Selection: Discrete TPM (If you have a discrete TPM module installed)
  - Erase fTPM NV for factory reset: Enabled
- CPU Configuration
  - PSS Support: Enabled
  - NX Mode: Enabled
  - SVM Mode: Enabled
  - SMT Mode: Enabled
- CPU Configuration
  - PSS Support: Enabled
    - PSS = Performance Supported States. This enables the OS to control the CPU voltage and frequency.
  - NX Mode: Enabled
    - NX bit = no-execute bit.
      This is a security feature that enables the OS to mark memory regions as non-executable.
  - SVM Mode: Enabled
    - SVM = Secure Virtual Machine, AMD's CPU virtualization technology.
      It's also known as AMD-V and is comparable to Intel VT-x.
  - SMT Mode: Enabled
    - SMT = Simultaneous Multithreading
- PCI Subsystem Settings
  - **Above 4G Decoding: Enabled**
  - **Re-Size BAR Support: Auto**
    - This is important for GPU performance
  - **SR-IOV Support: Enabled**
    - This is important if you use virtual machines with PCIe passthrough.
  - **BME DMA Mitigation: Enabled**
    - BME = Bus Master Enable. This setting prevents DMA until the OS is ready to handle it securely.
  - Hot-Plug Support: Enabled
- USB Configuration
  - Legacy USB Support: enable this if your keyboard does not work in some bootable tool or OS installer that you use
  - XHCI Hand-off: Enabled
    - When enabled, the UEFI/BIOS hands off control of USB 3.x devices to the OS.
  - USB Single Port Control: all enabled
- Network Stack Configuration
  - Network Stack: Disabled (Unless you need PXE booting)
- SATA Configuration
  - SATA Port Enable: Enabled
  - SATA Mode: AHCI
    - Motherboard RAID is also known as FakeRAID, as it's not a real hardware RAID.
      You should use software RAID instead, e.g. Windows Storage Spaces or ZFS.
  - **NVMe RAID mode: Disabled**
  - SMART Self Test: Enabled
    - This enables monitoring the health of SATA and NVMe drives.
  - Hot Plug: Disabled for all ports unless you have e.g. a hot-swappable drive bay
- Onboard Devices Configuration
  - ASMedia Storage Controller: Enabled
    - **ASPM Support: Enabled**
  - ASMedia Storage Controller 2: Enabled
    - **ASPM Support: Enabled**
  - Asmedia USB 3.2 Gen2x2 Controller: Enabled
  - USB Type C Power Switch: Auto
    - If you have USB-c devices that are not compliant with the
      [USB-PD standard](https://en.wikipedia.org/wiki/USB_hardware#USB_Power_Delivery),
      and therefore cannot be charged with this setting, then you should charge them with other means.
  - PCIEX16_1 Bandwidth: X16 Mode
  - PCIEX16_2 Bandwidth: X8 Mode
  - PCIEX16_3 Bandwidth: X16 Mode
  - **PCIEX16_4 Bandwidth: X8 Mode**
    - I have a GPU installed in this slot and therefore it should have as much bandwidth as possible.
      This setting disables the M.2_2(SOCKET3) slot, which is the one right above this PCIe slot.
  - M.2_3 Bandwidth: X2 Mode
    - Setting this to X4 Mode would disable the ASM1061 SATA controller, which controls the SATA6G_E1-4 ports.
  - PCIEX16_1 Mode: Auto
  - PCIEX16_2 Mode: Auto
  - PCIEX16_3 Mode: Auto
  - PCIEX16_4 Mode: Auto
  - M.2_1 Link Mode: Auto
  - M.2_3 Link Mode: Auto
  - DIMM.2 M.2_1 Link Mode: Auto
  - DIMM.2 M.2_2 Link Mode: Auto
  - SB Link Mode: Auto
  - Intel LAN Controller: Enabled
    - Intel LAN OPROM: Disabled (Unless you need to use PXE booting on this LAN port)
  - 10G LAN Card: Enabled
    - 10G LAN PXE Option ROM: Disabled (Unless you need to use PXE booting on this LAN port)
  - Wi-Fi 6 (802.11ax) Controller: Enabled
    - Don't forget to install the Wi-Fi antennae to the back of the computer case.
  - Bluetooth Controller: Enabled
  - HD Audio Controller: Enabled
  - [AMS1074 Controller](https://www.asmedia.com.tw/product/3EeyQa9SXazjBHPB/1C8Yq95SX9YT1zy8.html) (Back): Enabled
    - This is the USB 3.2 controller for the rear ports.
  - ASM1074 Controller (Front): Enabled
    - This is the USB 3.2 controller for the front/internal ports.
  - RGB LED lighting
    - **When system is in working state: Stealth Mode**
      - I want to enable the lighting only when I'm showing my setup.
        Having it disabled will also slightly reduce the amount of light available
        for any possible algae in the liquid cooling, slowing their growth.
    - **When system is in sleep, hibernate or soft off states: Stealth Mode**
  - USB power delivery in Soft Off state (S5): Enabled
    (If you want to charge devices from the USB ports when the computer is off)
- APM Configuration
  - Restore AC Power Loss: Power Off
    - If you are using the computer as a server, then you may want to set this to *Power on* or *Last State*.
  - ErP Ready: Disabled
    - If you don't need the USB ports to remain on and don't need wake-on-LAN,
      then you should enable this to reduce power consumption when the computer is off.
  - **Power on By PCI-E: Enabled**
    - This enables wake-on-LAN.
  - Power On By RTC: Disabled
    - Enable this only if you want the computer to turn on automatically at a set time.


###### AMD CBS
Leave these at default unless you know what you're doing.
Below is a list of the default values.

- CPU Common Options
  - Performance
    - Custom Core Pstates
      - Custom Pstate0: Auto
  - Prefetcher Settings
    - L1 Stream HW Prefetcher: Auto
    - L2 Stream HW Prefetcher: Auto
  - RedirectForReturnDis: Auto
  - Core Performance Boost: Auto
  - **Global C-state Control: Auto**
    - On some AMD CPUs, enabling this manually may help with stuttering.
    - For debugging system crashes, you may want to disable this.
- DF Common Options
  - Scrubber
    - DRAM scrub time: Auto
    - Poison scrubber control: Auto
    - Redirect scrubber control: Auto
    - Redirect scrubber limit: Auto
  - Memory Addressing
    - NUMA nodes per socket: Auto
    - Memory interleaving: Auto
    - memory interleaving size: Auto
    - 1TB remap: Auto
    - DRAM map inversion: Auto
  - ACPI
    - ACPI RSAT L3 Cache As NUMA Domain: Auto
    - ACPI SLIT Distance Control: Auto
    - ACPI SLIT remote relative distance: Auto
  - Link
    - GMI encryption control: Auto
    - xGMI encryption control: Auto
    - CAKE CRC perf bounds Control: Auto
    - 4-link xGMI max speed: Auto
    - 3-link xGMI max speed: Auto
    - xGMI TXEQ Mode: Auto
  - Disable DF to external downstream IP SyncFloodPropagation: Auto
  - Disable DF sync flood propagation: Auto
  - Freeze DF module queues on error: Auto
  - CC6 memory region encryption: Auto
  - System probe filter: Auto
  - Memory Clear: Auto
  - PSP error injection support: False
- UMC Common Options
  - DDR4 Common Options
    - DRAM Timing Configuration
      - Overclock: Auto
    - DRAM Controller Configuration
      - DRAM Power Options
        - Power Down Enable: Auto
        - Disable Burst/Postponed Refresh: Auto
        - DRAM Maximum Activate Count: Auto
      - Cmd2T: Auto
      - Ger Down Mode: Auto
    - CAD Bus Configuration
      - CAD Bus Timing User Controls: Auto
      - CAD Bus Drive Strength User Controls: Auto
    - Data Bus Configuration
      - Data Bus Configuration User Controls: Auto
    - Common RAS
      - Data Poisoning: Auto
      - DRAM Post Package Repair: Disable
      - RCD Parity: Auto
      - DRAM Address Command Parity Retry: Auto
      - Max Parity Error Replay: 8
      - Write CRC Enable: Auto
      - DRAM Write CRC Enable and Retry Limit: Auto
      - Max Write CRC Error Replay: 8
      - Disable Memory Error Injection: True
      - ECC Configuration
        - DRAM ECC Symbol Size: Auto
        - **DRAM ECC Enable: Auto**
          - "Auto will set ECC to enable."
        - DRAM UECC Retry: Auto
    - Security
      - TSME: Auto
        - TSME = Transparent SME
      - Data Scramble: Auto
    - Phy Configuration
      - PMU Training
        - DFE Read Training: Auto
        - FFE Write Training: Auto
        - PMU Pattern Bits Control: Auto
        - MR6VrefDQ Control: Auto
        - CPU Vref Training Seed Control: Auto
  - DRAM Memory Mapping
    - Chipset Interleaving: Auto
    - BankGroupSwap: Auto
    - BankGroupSwapAlt: Auto
    - Address Hash Bank: Auto
    - Address Hash CS: Auto
    - Address Hash Rm: Auto
    - SPD Read Optimization: Enabled
  - Memory MBIST
    - MBIST Enable: Disabled
    - Data Eye
      - Pattern Select: PRBS
      - Pattern Length: 3
      - Aggressor Channel: 1 Aggressor Channel
      - Aggressor Static Lane Control: Disabled
      - Aggressor Static Lane Select Upper 32 bits: 0
      - Aggressor Static Lane Select Lower 32 bits: 0
      - Aggressor Static Lane Select ECC: 0
      - Aggressor Static Lane Value: 0
      - Target Static Lane Control: Disabled
      - Target Static Lane Select Upper 32 bits: 0
      - Target Static Lane Select Lower 32 bits: 0
      - Target Static Lane Select ECC: 0
      - Target Static Lane Value: 0
      - Worst Case Margin Granularity: Per Chip Select
      - Read Voltage Sweep Step Size: 1
      - Read Timing Sweep Step Size: 1
      - Write Voltage Sweep Step Size: 1
      - Write Timing Sweep Step Size: 1
- NBIO Common Options
  - **IOMMU: Auto**
    - IOMMU is necessary for PCIe passthrough, and useful for virtualization in general.
    - If there are PCIe issues, then disabling this may help.
  - XFR Enhancement
    - Accepted
      - Precision Boost Overdrive: Auto
      - Precision Boost Overdrive Scalar: Auto
    - FCLK Frequency: Auto
    - SOC OVERCLOCK VID: 0
    - UCLK DIV1 MODE: Auto
    - VDDP Voltage Control: Auto
    - VDDG Voltage Control: Auto
    - SoC/Uncore OC Mode: Auto
    - LN2 Mode: Auto
  - ACS Enable: Auto
  - PCIe Ten Bit Tag Support: Auto
  - SMU Common Options
    - cTDP Control: Auto
    - EfficiencyModeEn: Auto
    - Package Power Limit Control: Auto
    - APBDIS: Auto
    - DF Cstates: Auto
    - CPPC: Auto
    - CPPC Preferred Cores: Auto
    - NBIO LCLK DPM
      - NBIO DPM Control: Auto
  - Early Link Speed: Auto
  - Preferred IO: Auto
  - CV test: Auto
  - Loopback Mode: Auto


##### AMD PBS
Leave these at default unless you know what you're doing.
Below is a list of the default values.

- Mmio Aove 4G Limit: Auto
- PM L1 SS: Auto
- Data Link Feature Exchange: Auto
- PCIE REDRIVER TX (J3600): Enabled
  - PCIE REDRIVER TX (J3600)
    - Equalizer Setting (db): 3.0_4.2_5.8_9.4
    - Flat Gain Setting (db): -0.5
    - Swing Setting (mVp-p): 1000
  - PCIE REDRIVER TX (J3600)
    - Equalizer Setting (db): 1.8_2.7_3.9_7.0
    - Flat Gain Setting (db): 1
    - Swing Setting (mVp-p): 1000
  - PCIE REDRIVER RX (J3600)
    - Equalizer Setting (db): 0.2_1.0_2.3_5.6
    - Flat Gain Setting (db): -0.5
    - Swing Setting (mVp-p): 1000
  - PCIE REDRIVER RX (J3600)
    - Equalizer Setting (db): 2.1_3.3_4.8_8.5
    - Flat Gain Setting (db): -0.5
    - Swing Setting (mVp-p): 1000

##### AMD Overclocking
Leave these at default unless you know what you're doing.
Below is a list of the default values.

- Manual CPU Overclocking
  - CPU Frequency: 0
  - CPU Voltage: 0
  - CPU Core Count Control
    - CCD Control: Auto
    - Core control: Auto
    - SMT Control: Auto
- DDR and Infinity Fabric Frequency/Timings
  - DDR Frequency and Timings
    - DRAM Timing Configuration
      - Overclock: Auto
    - DRAM Controller Configuration
      - DRAM Power Options
        - Power Down Enable: Auto
      - Cmd2T: Auto
      - Gear Down Mode: Auto
    - CAD Bus Configuration
      - CAD Bus Timing User Controls: Auto
      - CAD Bus Drive Strength User Controls: Auto
    - Data Bus Configuration
      - Data Bus Configuration User Controls: Auto
  - Infinity Fabric Frequency and Dividers
    - Infinity Fabric Frequency and Dividers: Auto
- Precision Boost Overdrive
  - Precision Boost Overdrive: Auto
- LN2 Mode
  - Auto
- SoC Voltage
  - SoC Voltage: 0
- SoC/Uncore OC Mode
  - SoC/Uncore OC Mode: Disabled
- VDDP Voltage Control
  - VDDP Voltage Control: Auto
- VDDG Voltage Control
  - VDDG Voltage Control: Auto
- Gaming Mode
  - Gaming Mode: Disable
- NUMA nodes per socket
  - NUMA nodes per socket: Auto


##### Monitor
Q-Fan Tuning
- These settings are specific to my water cooling setup.
  Please see the list of components above.
- CPU Q-Fan Control: PWM Mode
  - CPU Fan Step Up: 0 sec
  - CPU Fan Step Down: 0 sec
  - CPU Fan Speed Lower Limit: 400 RPM
  - CPU Fan Profile: Manual
    - CPU Upper Temperature: 80
    - CPU Fan Max. Duty Cycle (%): 100
    - CPU Middle Temperature: 50
    - CPU Fan Middle Duty Cycle (%): 50
    - CPU Lower Temperatrue: 40
    - CPU Fan Min. Duty Cycle (%): 30
- Chassis Fan(s) Configuration
  - Q-Fan Source: CPU
  - Same settings as for CPU fan
- Node Power Supply Unit Fan(s) Configuration
  - Node Power Supply Unit Fan Q-Fan Control: Disabled
    - My system does not have a PSU fan connected to the motherboard.
- WATER PUMP+ 1 Control: PWM Mode
  - WATER PUMP+ 1 Fan Q-Fan Source: CPU
  - WATER PUMP+ 1 Upper Temperature: 70
  - WATER PUMP+ 1 Fan Max. Duty Cycle (%): 100
  - WATER PUMP+ 1 Middle Temperature: 50
  - WATER PUMP+ 1 Fan Middle Duty Cycle (%): 80
  - WATER PUMP+ 1 Lower Temperature: 40
  - WATER PUMP+ 1 Fan Min. Duty Cycle (%): 50
- WATER PUMP+ 2 Control: PWM Mode
  - Same settings as for WATER PUMP+ 1
- VRM Heatsink Fan Q-Fan Control: Disabled
  - My system has a waterblock that cools the VRM
- Chipset Fan Q-Fan Control: PWM Mode
  - Chipset Fan Q-Fan Source: Chipset
  - Chipset Fan Step Up: 0 sec
  - Chipset Fan Step Down: 0 sec
  - PCH Fan Speed Low Limit: Ignore
  - Chipset Fan Upper Temperature: 93
  - Chipset Fan Max. Duty Cycle (%): 100
  - Chipset Fan Middle Temperature: 60
  - Chipset Fan Middle Duty Cycle (%): 40
  - Chipset Fan Lower Temperature: 55
  - Chipset Fan Min Duty Cycle (%): 0


##### Boot
- Boot Configuration
  - Fast Boot: Enabled
    - Next Boot after AC Power Loss: Normal Boot
  - **Boot Logo Display: Disabled**
    - This way you get more info on the screen during boot.
  - POST Report: 5 sec
  - Bootup NumLock State: On
  - Wait For 'F1' If Error: Enabled
    - You may want to disable this if using the computer as a server.
  - Option ROM Messages: Force BIOS
    - If there is a boot-up message from an option ROM, this setting forces it to be shown instead of the ASUS logo.
  - Interrupt 19 Capture: Disabled
    - This setting enables option ROMs to take over the boot process.
      Keep this disabled unless you need it for booting from a specific device
      such as an external hardware RAID controller.
  - Setup Mode: Advanced Mode
- CSM (Compatibility Support Module)
  - **Launch CSM: Disabled** (Unless you need to boot a non-UEFI OS or tool)
- Secure Boot
  - **OS Type**
    - If you have only Windows installed: Windows UEFI mode
    - If you have Linux installed (with or without Windows dual-boot): Other OS
  - Key Management
    - If you have bought the motherboard used,
      then you should clear the secure boot keys and install the default secure boot keys
      to ensure that no custom keys are left by the previous owner.
- Boot Option #1: Your OS EFI bootloader
- Boot Option #2: Disabled
  - This should be disabled on dual-boot setups to ensure that
    the computer does not accidentally boot to Windows without going through GRUB,
    as this would change the TPM registers and therefore reset Windows Hello and BitLocker.
- AMI Native NVMe Driver Support: Enabled
  - This may be needed for booting from an NVMe SSD.


##### Tool
- ASUS Secure Erase
  - If you have bought any of your SSDs used,
    then you should use this tool to securely erase them before installing the OS.
    This will also tell the SSDs that there is no data on them,
    so that their controllers can reorganize the storage cells for optimal wear leveling.
- **Flexkey: Aura On/Off**
- ASUS User Profile
  - Once you have set all the settings you want and rebooted to ensure that they work,
    then you should save the settings as a profile so that you can easily restore them later if needed.
    One good naming convention for the settings is to use the date when the settings were applied.
- ASUS Armoury Crate
  - Download & Install ARMOURY CRATE app: Enabled
    - This installs the ASUS Armoury Crate software in Windows automatically.
      It's used for e.g. controlling the OLED and RGB lighting.


### agx-l14
- ThinkPad L14 Gen 5 (21L2-S0V400)
- CPU: [Intel Core Ultra 5 125U](https://www.intel.com/content/www/us/en/products/sku/237330/intel-core-ultra-5-processor-125u-12m-cache-up-to-4-30-ghz/specifications.html),
  [PassMark](https://www.cpubenchmark.net/cpu.php?cpu=Intel+Core+Ultra+5+125U&id=5840)
- GPU: Intel integrated
- RAM: 32 GB
- SSD: 1 TB


### agx-t480
- ThinkPad T480: [Wikipedia](https://en.wikipedia.org/wiki/ThinkPad_T_series#T480)
- CPU: [Intel Core i7-8550U](https://www.intel.com/content/www/us/en/products/sku/122589/intel-core-i78550u-processor-8m-cache-up-to-4-00-ghz/specifications.html),
  [PassMark](https://www.cpubenchmark.net/cpu.php?cpu=Intel+Core+i7-8550U+%40+1.80GHz&id=3064)
- GPU
  - Nvidia GeForce MX150: [TechPowerUp](https://www.techpowerup.com/gpu-specs/geforce-mx150.c2959)
    - 2 GB GDDR5
    - Pascal architecture
    - Last supported driver: 580
  - Intel HD Graphics 620
- RAM: 32 GB DDR4 2400 MHz
- SSD: 1 TB, M.2 2280, NVMe, Opal 2.0
- Display: 14" FHD IPS, 250 nits, anti-glare, touch
- Battery: 24 Wh internal + 72 Wh removable = 96 Wh
- Wi-Fi: [Intel Dual Band Wireless-AC 8265](https://www.intel.com/content/www/us/en/products/sku/94150/intel-dual-band-wirelessac-8265/specifications.html)
- WWAN: Fibocom L830-EB
- Fingerprint reader
- Smart card reader
- NFC


### agx-h12
- CPU: AMD EPYC 7302P:
  [TechPowerUp](https://www.techpowerup.com/cpu-specs/epyc-7302p.c2262),
  [Wikipedia](https://en.wikipedia.org/wiki/Zen_2#Server_CPUs),
  [PassMark](https://www.cpubenchmark.net/cpu.php?cpu=AMD+EPYC+7302P&id=3610)
  - 16 cores, 32 threads, Zen 2 (Rome) architecture
- Motherboard: [Supermicro H12SSL-i](https://www.supermicro.com/en/products/motherboard/h12ssl-i):
  [Ebay](https://www.ebay.com/itm/394219440410)
- RAM: 8x 32 GB = 256 GB
  SK hynix DDR4 2400 MHz ECC RDIMM (HMA84GR7AFR4N-UH, HP PN 809083-091):
  [Ebay](https://www.ebay.com/itm/305810502003)
- GPU
  - NVIDIA RTX 3070:
    [TechPowerUp](https://www.techpowerup.com/gpu-specs/geforce-rtx-3070.c3674),
    [Wikipedia](https://en.wikipedia.org/wiki/GeForce_RTX_30_series#Desktop)
    - 8 GB GDDR6
    - FP64: 317.4 GFLOPS (1/64 of FP32)
    - Used for LLM inference
    - This GPU used to be in my [agx-z2e](#agx-z2e) desktop.
  - Intel Arc A380:
    [TechPowerUp](https://www.techpowerup.com/gpu-specs/arc-a380.c3913),
    [Wikipedia](https://en.wikipedia.org/wiki/Intel_Arc#Desktop),
    [hinta.fi](https://hinta.fi/3642597/asrock-challenger-intel-arc-a380-challenger-itx-6gb-oc)
    - 6 GB GDDR6
    - Used for video transcoding, including AV1
  - NVIDIA Quadro P2200:
    [TechPowerUp](https://www.techpowerup.com/gpu-specs/quadro-p2200.c3442)
    - 5 GB GDDR5X
    - Last supported driver: 580
    - Used for image recognition
- SSD
  - [Samsung 980 1TB (MZ-V8V1T0)](https://download.semiconductor.samsung.com/resources/data-sheet/Samsung_NVMe_SSD_980_Data_Sheet_Rev.1.1.pdf):
    [hinta.fi](https://hinta.fi/2559345/samsung-980),
    [Amazon.de](https://www.amazon.de/dp/B08TJ2649W)
    - PCIe 3.0 x4 NVMe M.2 2280
    - For Proxmox hypervisor on [Mortar](./virtualization#mortar)-encrypted LUKS+LVM+ext4
  - [Corsair Force MP600 2TB (CSSD-F2000GBMP600)](https://www.corsair.com/us/en/p/data-storage/cssd-f2000gbmp600/force-series-gen-4-pcie-mp600-2tb-nvme-m-2-ssd-cssd-f2000gbmp600):
    [TechPowerUp](https://www.techpowerup.com/ssd-specs/corsair-mp600-2-tb.d374)
    - PCIe 4.0 x4 NVMe M.2 2280
    - For virtual machines on encrypted ZFS
    - This SSD used to be in my [agx-z2e](#agx-z2e) desktop.
- HDD
  - 6x 18 TB RAIDZ2 = 72 TB fault-tolerant
    - Seagate Exos X18 18 TB (ST18000NM000J, PN: 2TV103-002, SATA3, 7200 RPM, 256 MB cache, CMR):
      [hinta.fi](https://hinta.fi/1967240/seagate-enterprise-st18000nm000j),
      [Amazon.de](https://www.amazon.de/-/en/Seagate-Enterprise-Hyperscale-FastFormat-ST18000NM000J/dp/B08JV6PP9B)
  - SAS Slim 4.0 74pin 8i (SFF-8654) &rarr; 2x Mini SAS 36pin 4i (SFF-8087):
    [Amazon.de](https://www.amazon.de/-/en/dp/B09Q5GDFHZ)
  - 4x SATA &rarr; Mini SAS 36pin 4i (SFF-8087) reverse breakout cable:
    [Amazon.de](https://www.amazon.de/dp/B07QMFB385)
    - For connecting the onboard SATA ports to the Mini SAS port on the backplane of the case
- Network card: Mellanox ConnectX-3 MCX312A-XCBT 10 Gbps SFP+:
  [Ebay](https://www.ebay.com/itm/133642060744)
- TPM: [AOM-TPM-9665V-S](https://www.supermicro.com/en/products/accessories/addon/aom-tpm-9665v.php):
  [hinta.fi](https://hinta.fi/1236413/supermicro-tpm-module-tcg-2-0-any-tpm-mb)
- PSU: [Corsair 1600W AX1600i (CP-9020087-EU)](https://www.corsair.com/eu/en/p/psu/cp-9020087-eu/ax1600i-digital-atx-power-supply-1600-watt-fully-modular-psu-eu-cp-9020087-eu)
  - The same as in [agx-z2e](#agx-z2e)
- Case: [Inter-Tech 4U-4416 88887120](https://www.inter-tech.de/productdetails/4U-4416_EN.html):
  [Amazon.de](https://www.amazon.de/dp/B01D63MXUW)
  - Rack mounting rails: [Amazon.de](https://www.amazon.de/dp/B074KDZGLK)
- CPU cooler: [Arctic Freezer 4U SP3](https://www.arctic.de/en/Freezer-4U-SP3/ACFRE00081A)
- Fans: 3x [Noctua NF-A12x25](https://www.noctua.at/en/products/nf-a12x25-pwm):
  [hinta.fi](https://hinta.fi/1458444/noctua-nf-a12x25-pwm),
  [Amazon.de](https://www.amazon.de/dp/B07C5VG64V)


### agx-ud7
- CPU: Intel Core i7-930:
  [TechPowerUp](https://www.techpowerup.com/cpu-specs/core-i7-930.c718),
  [PassMark](https://www.cpubenchmark.net/cpu.php?cpu=Intel+Core+i7-930+%40+2.80GHz&id=835)
- Motherboard: [Gigabyte GA-X58A-UD7 (rev. 1.0)](https://www.gigabyte.com/Motherboard/GA-X58A-UD7-rev-10)
- GPU
  - 1st: ATI Radeon HD 5700
  - 2nd: NVIDIA GTX 760: [TechPowerUp](https://www.techpowerup.com/gpu-specs/geforce-gtx-760.c1857)
  - 3rd: NVIDIA GTX Titan: [TechPowerUp](https://www.techpowerup.com/gpu-specs/geforce-gtx-titan.c1996)
    - Moved to [agx-z2e](#agx-z2e)
- RAM: DDR3
  - 1st: 3x 2 GB = 6 GB
  - 2nd: 6x 4 GB = 24 GB
- SSD: OCZ Vertex 4 256 GB (VTX4-25SAT3-256G)
- HDD: 2x 1 TB RAID 1

This setup overclocked quite nicely.
When it was new, I was able to achieve these overclocks for a long time:
- CPU: 2.8 GHz &rarr; over 4 GHz
- Motherboard: 100 MHz &rarr; 200 MHz base clock


### agx-p4 (MMXPC)
- CPU: Intel Pentium 4 3.00 GHz
  - Single-core, Hyper-Threading
- Motherboard
  - [ASUS P4P800 Deluxe](https://www.asus.com/supportonly/p4p800%20deluxe/helpdesk_manual/)
  - Chipset: Intel 82865PE
  - BIOS
    - Version: 08.00.09
    - Build Date: 08/20/03
    - ID: P4P81086
  - Requires PS/2 keyboard and/or mouse to boot beyond GRUB
- RAM: 3 GB DDR1
  - 2x 1 GB + 2x 512 MB
- GPU: ATI Radeon HD 4600 (AGP)
- HDD: 2x 200 GB IDE, Seagate Barracude 7200.7
- OS
  - Debian 12
  - Windows XP

#### BIOS settings
- Advanced
  - Chipset
    - MPS Revision: 1.4
  - PCIPnP
    - Plug And Play O/S: Yes
  - USB Configuration
    - USB 2.0 Controller Mode: HiSpeed (480 Mbps)
  - Speech Option
    - Report IDE Error: Enabled
- Power
  - ACPI 2.0 Support: Yes
  - APM Configuration
    - Video Power Down Mode: Suspend
    - Hard Disk Power Down Mode: Suspend
    - System Thermal: Enabled
  - Hardware Monitor
    - Q-Fan Control: Enabled
- Boot
  - Boot Settings Configuration
    - Full Screen Logo: Disabled


### GA-P55A-UD6
- CPU: Intel Core i5-750:
  [TechPowerUp](https://www.techpowerup.com/cpu-specs/core-i5-750.c649),
  [PassMark](https://www.cpubenchmark.net/cpu.php?cpu=Intel+Core+i5-750+%40+2.67GHz&id=772)
- Motherboard: [Gigabyte GA-P55A-UD6](https://www.gigabyte.com/Motherboard/GA-P55A-UD6-rev-10)
- GPU: AMD Radeon HD **TODO**
- RAM: 12 GB DDR3
  - 2x 2 GB 1600 MHz Kingston 9905403-111.A00LF (2009-W50)
  - 2x 4 GB 1066 MHz Kingston 99U5471-021.A00LF (2011-W49)

#### BIOS settings
- MB Intelligent Tweaker (M.I.T.)
  - Advanced Frequency Settings
    - Base Clock (BCLK) Control: default is 133, can be raised up to 150
- Advanced BIOS Features
  - Quick Boot: Enabled
  - HDD S.M.A.R.T. Capability: Enabled
  - Full Screen LOGO Show: Disabled
  - Init Display First: PEG
- Integrated Perpherals
  - PCH SATA Control Mode: AHCI
  - Green LAN: Enabled
  - eSATA Ctrl Mode: AHCI
  - GSATA Ctrl Mode: AHCI
- Power Management Setup
  - HPET Mode: 64-bit mode
  - ErP Support: Enabled (if you don't use Wake-on-LAN)


### Lenovo ThinkCentre M700
- Model: 10HYS0B300
- CPU: [Intel Core i5-6400T](https://www.intel.com/content/www/us/en/products/sku/88187/intel-core-i56400t-processor-6m-cache-up-to-2-80-ghz/specifications.html):
  [TechPowerUp](https://www.techpowerup.com/cpu-specs/core-i5-6400.c1830),
  [PassMark](https://www.cpubenchmark.net/cpu.php?cpu=Intel+Core+i5-6400T+%40+2.20GHz&id=2668)
- RAM: 16 GB 2133 MHz
- SSD: Samsung MZ5TY256HDHP-000L7


#### BIOS settings
- Devices
  - PCI Express Configuration
    - ASPM Support: Auto
- Advanced
  - CPU Setup
    - Intel(R) Virtualization Technology: Enabled
    - VT-d: Enabled
- Power
  - Enhanced Power Saving Mode: Enabled (if you don't use Wake-on-LAN)
  - Intelligent Cooling Engine (ICE)
    - ICE Performance Mode: Better Thermal Performance
  - Automatic Power On
    - Wake from PCI Modem: Disabled
    - Wake from PCI Device: Disabled
- Security
  - Allow Flashing BIOS to a Previous Version: No
  - TCG Feature Setup
    - Security Chip: Active
  - Chassis Inrusion Detection: Enabled


### [Lenovo ThinkStation P330 Tiny](https://www.lenovo.com/fi/fi/p/workstations/thinkstationp/thinkstation-p330-tiny/33ts3tp330x)
- Thunderbolt
  - [Motherboard hearders](https://www.reddit.com/r/AskElectronics/comments/1i0w0ec/can_you_help_me_identify_these_ports_on_a_lenovo/)
- Boot keys
  - F1: BIOS/UEFI settings
  - F10: Hardware diagnostics
  - F12: Boot selection
  - Ctrl+P: Intel ME
  - Alt+P: Power on by keyboard
- Installation process
  - Update the BIOS from a USB drive
  - (Take a note of the MAC address in the BIOS)
  - Reset BIOS settings
    - Load optimized defaults
    - Reboot
  - Reset the firmware TPM
    - Reboot
  - Reset discrete TPM
    - Reboot
  - Reset Intel SGX
    - Advanced → SGX → Change owner EPOCH
  - Reset Secure Boot
  - Reset Intel ME
    - Advanced -> Intel Manageability
    - Reboot
  - BIOS/UEFI settings to change from the defaults
    - Advanced &rarr; CPU Setup &rarr; TxT: Enable
    - Advanced &rarr; Intel Manageability &rarr; Intel Manageability Control: Disabled
    - Security
      - Set Administrator Password
      - Allow Flashing BIOS to a Previous Version: No
      - Require Admin. Pass. for F12 Boot: Yes
      - Chassis Intrusion Detection: Yes
      - Configuration Change Detection: Yes
      - Hard Disk Password (if supported by your SSD)
        - M.2 Drive 1 Password: User
        - Reboot
  - Wipe the SSD
    - Security Erase HDD Data &rarr; Erase M.2 Drive 1 Data
    - (This requires the HDD password to be set, and this will disable the password.)
  - Install Windows (or Linux)
  - (Disable automatic sleep)
  - Join to the domain
    - Move the computer to the correct OU
    - Reboot
  - Enable BitLocker
  - Windows Update
  - Install the scripts
  - Reboot
  - Update Intel ME
  - Update SIO firmware
  - Install default software
  - Run the maintenance script
