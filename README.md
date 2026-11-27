# Samsung Galaxy A20s SM-A207F: Bootloop Recovery on macOS

[English](README.md) | [Русский](README.ru.md)

This is a field report about restoring one Samsung Galaxy A20s **SM-A207F/DS** that was stuck in a bootloop. Android eventually reached its setup screen, but system apps kept crashing. After a factory reset from Recovery, the owner confirmed that the phone was working again.

> This was tested on one device. It is not a guaranteed repair for every Galaxy A20s. Flashing and factory reset erase data; the wrong firmware or an interrupted write can leave the phone unable to boot.

## Tested setup

- Phone: **Samsung Galaxy A20s SM-A207F/DS**
- Firmware: **A207FXXS5CWF1**, CSC **SER**, Android 11
- Computer: **MacBook Pro, Model Identifier Mac15,6**
- Chip: **Apple M3 Pro**
- Memory: **18 GB**
- macOS: **27.3**, build **26C5035r**
- Heimdall: **2.2.2**
- samloader-rs: **2.2.0**
- BL/AP/CP/CSC came from the same firmware package; MD5 checks passed for all four archives

The BL/AP filenames contained `CWF1`, while CP/CSC contained `CWD1`. This was the package as supplied; the files were not mixed manually.

## Commands and results

Commands are grouped by outcome. Failed attempts are clearly marked and are not presented as working steps.

### Initial check with Heimdall

```bash
/opt/homebrew/bin/brew install libusb
sudo /usr/local/bin/heimdall detect
sudo /usr/local/bin/heimdall print-pit --no-reboot
```

Result: Heimdall detected the phone and successfully read its PIT (partition table). This checked the connection; it did not flash the phone.

### Full flash over VCOM

The run was started with this script:

```bash
sudo /tmp/flash-a207f.sh
```

The script executed this command (line breaks are added for readability):

```bash
exec /tmp/samloader-check/samloader flash --usb-backend vcom \
  --BL /tmp/sm-a207f-fw/BL_A207FXXS5CWF1_CL22853213_QB66216199_REV00_user_low_ship_MULTI_CERT.tar.md5 \
  --AP /tmp/sm-a207f-fw/AP_A207FXXS5CWF1_CL22853213_QB66216199_REV00_user_low_ship_MULTI_CERT_meta_RKEY_OS11.tar.md5 \
  --CP /tmp/sm-a207f-fw/CP_A207FXXS5CWD1_CP24146646_CL22853213_QB64716508_REV00_user_low_ship_MULTI_CERT.tar.md5 \
  --CSC /tmp/sm-a207f-fw/CSC_OMC_OXM_A207FOXM5CWD1_CL22853213_QB64716508_REV00_user_low_ship_MULTI_CERT.tar.md5 \
  --csc-code SER --erase
```

The `--erase` option erases user data. Most partitions, including `VENDOR` and `SYSTEM`, were written, but `USERDATA` did not finish. The transfer stopped at **600 MiB of 1.84 GiB** after retries:

```text
USERDATA flash failed
ERROR: Odin error: Failed to receive chunk response!
```

The log showed a transfer speed of about **33 KiB/s** for large partitions; the process took many hours.

### Detection and failed USERDATA-only attempt over nusb

The phone was detected with:

```bash
sudo /tmp/samloader-check/samloader --usb-backend nusb detect
```

The image was extracted from the AP archive for a separate attempt:

```bash
tar -xOf /tmp/sm-a207f-fw/AP_A207FXXS5CWF1_CL22853213_QB66216199_REV00_user_low_ship_MULTI_CERT_meta_RKEY_OS11.tar.md5 userdata.img.ext4.lz4 > /tmp/userdata.img.ext4.lz4
```

The extracted file was **1.3 GiB**. The attempt to flash it as an individual partition stopped before data transfer:

```bash
sudo /tmp/samloader-check/samloader --usb-backend nusb flash --partition USERDATA /tmp/userdata.img.ext4.lz4 --no-reboot
```

Result:

```text
ERROR: Failed to send handshake!
```

`detect` confirms that the phone is visible over USB; it does not confirm a successful flashing handshake. Do not repeat the nusb USERDATA-only command as a proven fix.

### Later read-only PIT check over VCOM

A later PIT read over VCOM completed successfully:

```bash
sudo /tmp/samloader-check/samloader --usb-backend vcom print-pit
```

This command reads the partition table and does not flash it.

## Recovery step that restored the phone

After the incomplete write, the phone showed a firmware update error screen, then booted to Android setup but continued crashing system apps. A factory reset was performed from Android Recovery:

1. Turn the phone off.
2. Connect it to the Mac with a USB cable. On Android 11, a USB connection to a computer may be required to enter Recovery.
3. Hold **Volume Up + Power**. At the Samsung logo, release Power but keep holding Volume Up until Recovery appears.
4. Select **Wipe data/factory reset** and confirm **Factory data reset**.
5. When it finishes, select **Reboot system now**.

The owner then confirmed the phone was working again. The first boot may take several minutes.

**A factory reset erases user data.** In this case, user data had already been erased with `--erase`.

## Findings and limitations

- The `USERDATA` failure did not mean the phone was permanently bricked: Android and Recovery remained accessible.
- The screen saying `An error has occurred while updating the device software` is an emergency firmware state. Volume Up on that screen does not act like confirmation on the separate `Warning` screen.
- In this case, the phone was restored after a Recovery reset. This does not guarantee that the same step will fix every interrupted flash.
- Do not use this firmware package for another model. Check the full model number in Download Mode.
- Do not disconnect the cable or let the Mac sleep during flashing. The first attempt was very slow and ended with an error.

## References

- [samloader-rs source and releases](https://github.com/topjohnwu/samloader-rs/releases)
- [A207FXXS5CWF1 firmware page for SER](https://samfw.com/firmware/SM-A207F/SER/A207FXXS5CWF1) — third-party catalog; verify the model, CSC, and checksums before use.
- [Galaxy A20s community: hardware modes](https://github.com/GalaxyA20s)

## Scope

This is a report of one recovered device, not a universal unbrick procedure. The report records the commands used and their outcomes, including the failed write attempts.

