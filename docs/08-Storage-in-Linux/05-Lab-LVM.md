# Lab - LVM

- Access Hands-On Labs here [Hands-On Labs](https://app.kodekloud.com/learn/course/the-linux-basics-course/module/e0021af2-9983-4bde-97a2-29255d3ea1da/lesson/9ad4d3e7-ea1a-4773-846b-8f7e36cdb4b9)

<details>
<summary>1. Information only</summary>

</br>Some commands in this lab must be run as the `root` user. Put `sudo` in front of these, and enter Bob's password (shown in the question) if asked.

</details>

<details>
<summary>2. Is LVM installed on this machine?</summary>

</br>Yes. The LVM commands work.

```bash
sudo pvdisplay
sudo lvs
```

</details>

<details>
<summary>3. What is the name of this <b>physical volume</b>?</summary>

</br>Look at `PV Name`. The answer is `/dev/vdd`.

```bash
sudo pvdisplay
```

</details>

<details>
<summary>4. What is the <b>size</b> of this physical volume?</summary>

</br>Look at `PV Size` in the `pvdisplay` output. The answer is `2GB`.

</details>

<details>
<summary>5. What is the name of the <b>volume group</b> created using this PV?</summary>

</br>Look at `VG Name` in the `pvdisplay` output. The answer is `vgdata`.

</details>

<details>
<summary>6. What are the size of the disks <b>/dev/vde</b> and <b>/dev/vdf</b> individually?</summary>

</br>Both are `1G`.

```bash
lsblk /dev/vde /dev/vdf
```

</details>

<details>
<summary>7. Create PV's using <b>/dev/vde</b> and <b>/dev/vdf</b></summary>

</br>Use `pvcreate`. You can give it both disks.

```bash
sudo pvcreate /dev/vde /dev/vdf
```

</details>

<details>
<summary>8. Create a new <b>volume group</b> called <b>caleston_vg</b> using the newly created PV's</summary>

</br>Use `vgcreate` with the name of the group, then the PVs.

```bash
sudo vgcreate caleston_vg /dev/vde /dev/vdf
```

</details>

<details>
<summary>9. Create a new logical volume called <b>data</b> from the <b>caleston_vg</b>. Size of the volume should be <b>1G</b></summary>

</br>Use `lvcreate` with `-L` for the size and `-n` for the name.

```bash
sudo lvcreate -L 1G -n data caleston_vg
```

</details>

<details>
<summary>10. Create an <b>ext4</b> filesystem on this logical volume and mount it at <b>/mnt/media</b></summary>

</br>Create the filesystem, then the mount point, then mount it.

```bash
sudo mkfs.ext4 /dev/caleston_vg/data
sudo mkdir /mnt/media
sudo mount /dev/caleston_vg/data /mnt/media
```

</details>

<details>
<summary>11. Add <b>500M</b> to the logical volume called <b>data</b>, then resize its <b>ext4</b> filesystem so that the extra space is available at <b>/mnt/media</b></summary>

</br>First extend the logical volume, then the filesystem on it. The `+` in `+500M` is important: it adds to the current size. You can do this while the filesystem is mounted.

```bash
sudo lvextend -L +500M /dev/caleston_vg/data
sudo resize2fs /dev/caleston_vg/data
```

Check the result:

```bash
sudo lvs
df -h /mnt/media
```

</details>
