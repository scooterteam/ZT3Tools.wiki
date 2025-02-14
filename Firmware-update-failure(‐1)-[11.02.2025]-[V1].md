## What’s going on?
Version V1 replaces your individual encryption key with a default one, which can cause issues when using your scooter later. What does this mean? You won’t be able to update the firmware using the official manufacturer’s app and will receive error 7 or -1.

During testing before the official release of ZT3Tools, we didn’t experience this issue, but users quickly started reporting it. Because of this, starting from version V2 and later, the use of this key as the default option for patching memory dumps has been removed.

## What did I do wrong?
Replacing the encryption key should have been optional from the beginning, rather than the default behavior when modifying the scooter’s memory through the script. I appreciate the users who pointed this out to me. I sincerely apologize to anyone who experienced this serious issue. This was not an intended thing.

## I used V1 to unlock my scooter. How can I fix firmware updates?
To fix this, you need a memory dump from your VCU before unlocking the scooter (before you flashed the _modded file to the VCU) and ZT3Tools [V3](https://github.com/scooterteam/ZT3Tools/releases/tag/v3) or newer.

If you no longer have this file, your last resort is a RAM dump. However, automatically recovering the key from RAM is not possible. If you lack both of these files, fixing firmware updates is no longer possible.

### Recommended fix:
1. Create a fresh memory dump of your VCU.
2. Copy the fresh `MEMORY_ZT3Pro.bin` file to `MEMORY_ZT3Pro_modded.bin`.
3. Run the script `fix_key.bat`. It will ask for the location of the old (unmodified, i.e., without _modded at the end) and new memory dump (provide the newly copied file with _modded at the end). It should confirm a successful encryption key change.
4. Flash the modified dump using `flash_memory_modded.bat`.
5. Done! Your scooter retains all data such as serial number, mileage, etc., and has its individual encryption key restored.

### Not recommended fix:
1. In the ZT3Tools-v1 folder containing your scooter's dump, run the `flash_memory.bat` script. This will restore the VCU to its pre-unlock state.  
2. Delete the `MEMORY_ZT3Pro_modded.bin` file from the folder, run `change_sn.bat`, and select your desired scooter region.
3. Flash the modified image using `flash_memory_modded.bat`.
4. Done! Your scooter now has a changed serial number and the correct encryption key, but all information like mileage has been reset to its pre-unlock state.

## I used V2 or a newer version of ZT3Tools to unlock my scooter. Does this affect me?
As long as you haven’t manually run the `change_key_to_default.bat` script, no. You can ignore this note.

## I don’t understand anything! I can’t restore my encrypting key!
Ask for help on the **ScooterHacking Discord**.