1. (dut) $ sudo /usr/share/vboot/bin/make_dev_ssd.sh --remove_rootfs_verification
2. Reboot. Your rootfs will be mounted read/write.
3. Replace system /usr/sbin/wdt_util with standalone wdt_util 
4. Reference
https://chromium.googlesource.com/chromiumos/docs/+/master/developer_mode.md