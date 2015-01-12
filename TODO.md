### Exclude

There are drivers we don't use - there's no point in porting them

- drivers/gpu/ion
- drivers/video/av8100
- drivers/gpu/drm
- include/drm

### Check and merge

```
 drivers/mmc/card/block.c                      |    9 +-
 drivers/mmc/core/bus.c                        |   10 +-
 drivers/mmc/core/core.c                       |   24 +-
 drivers/mmc/core/sd.c                         |    2 +-

 drivers/usb/gadget/android.c                  |   62 ++
 drivers/usb/gadget/composite.c                |  118 ++-
 drivers/usb/gadget/f_accessory.c              |    1 +
 drivers/usb/gadget/f_adb.c                    |    1 +
 drivers/usb/gadget/f_audio_source.c           |    5 +-
 drivers/usb/gadget/f_mass_storage.c           |   61 +-
 drivers/usb/gadget/f_mtp.c                    |    1 +
 drivers/usb/gadget/f_phonet.c                 |   44 +-
 drivers/usb/gadget/f_rndis.c                  |    2 +
 drivers/usb/gadget/rndis.c                    |   23 +-
 drivers/usb/gadget/storage_common.c           |    7 -
 drivers/usb/gadget/u_ether.c                  |    3 -
 drivers/usb/gadget/u_serial.c                 |    9 +-

 fs/proc/base.c                                |  230 ++++--

 net/netfilter/xt_qtaguid.c                    |    1 +
 net/netfilter/xt_qtaguid_internal.h           |   22 +-
 net/netfilter/xt_qtaguid_print.c              |   15 +-
 55 files changed, 2516 insertions(+), 286 deletions(-)
```

### wifi

Since bcmdhd is a problematic matter, it deserves a section of its own

```
 drivers/net/wireless/bcm4329/dhd_common.c     |   38 +-
 drivers/net/wireless/bcm4329/dhd_linux.c      |   11 +
 drivers/net/wireless/bcmdhd/include/aidmp.h   |    8 +-
 drivers/net/wireless/bcmdhd/include/bcmcdc.h  |   55 +-
 drivers/net/wireless/bcmdhd/include/bcmdefs.h |   65 +-
```

### check / low prio

```
 drivers/staging/android/lowmemorykiller.c     |   13 +-
```

### ignore

```
 drivers/gpu/ion/Kconfig                       |    1 +
 drivers/gpu/ion/Makefile                      |    2 +
 drivers/gpu/ion/ion.c                         | 1082 +++++++++++++++++++++++++
 drivers/gpu/ion/ion_carveout_heap.c           |   43 +
 drivers/gpu/ion/ion_heap.c                    |  129 +++
 drivers/gpu/ion/ion_priv.h                    |  173 ++++
 drivers/gpu/ion/ion_system_heap.c             |  341 ++++++++
```

### DONE / ignore

```
 net/bluetooth/hci_sock.c                      |    2 +-
 net/bluetooth/l2cap_core.c                    |    2 +-
 include/linux/ion.h                           |    1 +
 include/linux/mmc/mmc.h                       |    1 -
 include/net/cfg80211.h                        |    2 +-
 drivers/rtc/alarm.c                           |    4 -
 drivers/tty/serial/amba-pl011.c               |    2 +-
 drivers/cpufreq/cpufreq_interactive.c         |    1 +
 Documentation/cpu-freq/governors.txt          |    1 +
 arch/arm/common/fiq_debugger.c                |    2 +
 arch/arm/kernel/process.c                     |    1 +
 arch/arm/mach-ux500/include/mach/id.h         |    2 +-
 drivers/base/Kconfig                          |    7 +-
 drivers/base/power/main.c                     |   10 +-
 drivers/base/power/runtime.c                  |    2 -

 drivers/misc/uid_stat.c                       |   39 +-

 mm/ashmem.c                                   |    4 +-
 mm/madvise.c                                  |   10 +-
 mm/page_alloc.c                               |    2 +-
 mm/vmscan.c                                   |    1 -
```

