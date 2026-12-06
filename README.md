# Windows 11: Fix a 100 MB EFI Partition Without Reinstalling

A field-tested, in-place fix for Windows 11 laptops that ship with a 100 MB EFI System Partition (ESP).

## The problem
On a fleet of company laptops, I found a clear pattern:
- Laptops with a **100 MB** EFI partition kept asking for the **BitLocker recovery key** after updates.
- Laptops with **260 MB or more** did not.
- Lenovo Vantage BIOS updates failed with: `Flash Error: EFI System Partition is too small`.

The usual advice was a full wipe and reinstall. This guide fixes it **in place**, with no data loss and no reinstall.

## Result
- The laptop boots from a new 400 MB EFI partition
- BitLocker recovery prompts stopped
- BIOS updates install normally

Tested on: Lenovo ThinkPad, Windows 11 Enterprise, BitLocker enabled, Entra ID joined.

---

## ⚠️ Before you start
- Have the **BitLocker recovery key**, and confirm its Key ID matches the one stored in Entra ID or AD.
- Make sure user data is backed up (e.g. synced to OneDrive).
- Prepare a **Windows 11 boot USB**.
- Run all commands as Administrator.
- You are working on boot partitions. A mistake can make the laptop unbootable. Use at your own risk.

---

## Steps

### 1. Shrink C: to make space
```
diskpart
select volume C
shrink desired=500
```

### 2. Create the new 400 MB EFI partition
```
select disk 0
create partition efi size=400
format quick fs=fat32 label="System"
exit
```

### 3. Suspend BitLocker (in Windows)
```
manage-bde -protectors -disable C: -RebootCount 3
```

### 4. Copy boot files from the boot USB
If a policy such as `FDVDenyWriteAccess` blocks writing to the new partition inside Windows, **don't change the policy**. Do this step from the boot USB instead.

Boot from the USB, then press **Shift + F10** to open Command Prompt:
```
diskpart
list volume
select volume <number of the 400 MB SYSTEM volume>
assign
exit
```
> Tip: plain `assign` picks a free letter automatically. This helps on non-English keyboards where `=` is hard to type.

Then copy the boot files (replace `S:` with the letter you got):
```
C:\Windows\System32\bcdboot.exe C:\Windows /s S: /f UEFI /bootex
```

### 5. Verify the boot manager version
Check that `S:\EFI\Microsoft\Boot\bootmgfw.efi` is the **new** version (same size as the one on C:), not an older copy.
> Lesson learned: an old `bootmgfw.efi` causes error **0xc0430001** at boot.

### 6. Point the boot manager to the new partition (back in Windows)
```
bcdedit /set {bootmgr} device partition=S:
```
Reboot, then confirm:
```
bcdedit /enum {default}
```

### 7. Re-enable Windows Recovery
```
reagentc /setreimage /path C:\Windows\System32\Recovery
reagentc /enable
reagentc /info
```
`reagentc /info` should show **Enabled**.

### 8. Delete the old 100 MB EFI partition
```
diskpart
select disk 0
list partition
select partition <number of the old 100 MB EFI>
detail partition
delete partition override
exit
```
> Double-check with `detail partition` that it is the **100 MB** one before deleting.

### 9. Turn BitLocker protection back on
```
manage-bde -protectors -enable C:
```

---

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
