# Lab - Filesystems

- Access Hands-On Labs here [Hands-On Labs](https://app.kodekloud.com/learn/course/the-linux-basics-course/module/e0021af2-9983-4bde-97a2-29255d3ea1da/lesson/0d1a931c-685b-4ae8-be1e-7570902c075a)

<details>
<summary>1. Information only</summary>

</br>Some commands in this lab must be run as the `root` user. Put `sudo` in front of these, and enter Bob's password (shown in the question) if asked.

</details>

<details>
<summary>2. Which of the following filesystems does not use a <b>journal</b>?</summary>

</br>`ext2`. Journaling was added in `ext3`, and `ext4` has it too.

</details>

<details>
<summary>3. Out of the disks <b>/dev/vdd</b> and <b>/dev/vde</b>, which one has a filesystem created?</summary>

</br>Use `blkid`. It only prints a line for `/dev/vdd`, so that is the answer.

```bash
sudo blkid /dev/vdd /dev/vde
```

</details>

<details>
<summary>4. Can you find out the type of filesystem created in <b>/dev/vdd</b>?</summary>

</br>Look at the `TYPE` value. The answer is `ext2`.

```bash
sudo blkid /dev/vdd
```

</details>

<details>
<summary>5. Create an <b>ext4</b> filesystem on the disk <b>/dev/vde</b> and mount it at <b>/mnt/data</b></summary>

</br>Create the filesystem, then the mount point, then mount it.

```bash
sudo mkfs.ext4 /dev/vde
sudo mkdir /mnt/data
sudo mount /dev/vde /mnt/data
```

Check the result:

```bash
df -hT /mnt/data
```

</details>

<details>
<summary>6. What would happen to the mount <b>/mnt/data</b> after a system reboot?</summary>

</br>`/mnt/data will not be mounted`. The `mount` command only lasts until the next reboot. The filesystem and its data are not affected.

</details>

<details>
<summary>7. Make the mount persistent across reboot</summary>

</br>Add an entry to `/etc/fstab`.

```bash
sudo vi /etc/fstab
```

Add this line at the end, then save and exit:

```
/dev/vde /mnt/data ext4 rw 0 0
```

The fields are the device, mount point, filesystem type, options, dump and pass.

Or add the line without an editor. The `-a` is important, because without it `tee` replaces the whole file.

```bash
echo '/dev/vde /mnt/data ext4 rw 0 0' | sudo tee -a /etc/fstab
```

Check for mistakes. This prints nothing if all is well:

```bash
sudo mount -a
```

</details>
