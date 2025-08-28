# Repairing GRUB on Ubuntu 24

When GRUB gets corrupted and your system won’t boot, there are two main methods to fix it:

* **Use the Boot-Repair Tool (recommended)**
* **Manual repair (for advanced users)**

---

## 🔧 Method 1: Using Boot-Repair Tool (Recommended)

This is the easiest and most effective method.

### Steps:

1. **Boot from a Live Medium**
   Insert your Ubuntu 24 installation USB or CD and select **"Try Ubuntu"** to start the live environment.

2. **Open a Terminal**
   Once the desktop loads, open the terminal.

3. **Add the PPA and Install Boot-Repair**

   ```bash
   sudo add-apt-repository ppa:yannubuntu/boot-repair
   sudo apt update
   sudo apt install boot-repair
   ```

4. **Run Boot-Repair**
   Launch the tool from the menu or by running:

   ```bash
   boot-repair
   ```

5. **Select "Recommended repair"**
   Boot-Repair will attempt to automatically fix GRUB.

6. **Reboot**
   Once done, remove the live medium and reboot your system.

---

## ⚙️ Method 2: Manual Repair (Advanced)

This method requires extra caution and knowledge of disk partitions.

### Steps:

1. **Boot from a Live Medium**
   Start your computer with the Ubuntu 24 live USB or CD.

2. **Identify the Ubuntu Partition**

   ```bash
   sudo fdisk -l
   ```

   Or use **GParted** to find the partition (e.g., `/dev/sdaX`).

3. **Mount the Partition**

   ```bash
   sudo mount /dev/sdaX /mnt   # Replace sdaX with your partition
   ```

4. **Bind Mount Required Directories**

   ```bash
   for i in /sys /proc /run /dev; do sudo mount --bind "$i" "/mnt$i"; done
   ```

5. **Chroot into Your System**

   ```bash
   sudo chroot /mnt
   ```

6. **Update and Install GRUB**

   ```bash
   update-grub
   grub-install /dev/sda   # Adjust according to your disk
   ```

   ⚠️ On **EFI systems**, make sure the EFI partition is mounted before running `grub-install`.

7. **Exit and Reboot**

   ```bash
   exit
   sudo reboot
   ```

---

With these steps, you should be able to restore GRUB and boot back into Ubuntu 24.
