# Lab - Partitions

- Access Hands-On Labs here [Hands-On Labs](https://app.kodekloud.com/learn/course/the-linux-basics-course/module/e0021af2-9983-4bde-97a2-29255d3ea1da/lesson/a8c5c495-6933-40ff-9770-7efc3328aec3)

<details>
<summary>1. Information only</summary>

</br>Some commands in this lab must be run as the `root` user. Put `sudo` in front of these, and enter Bob's password (shown in the question) if asked.

</details>

<details>
<summary>2. How many <b>disk</b> type block devices are present in the system?</summary>

</br>Count the lines with `disk` in the `TYPE` column. The answer is `6` (`vda` to `vdf`).

```bash
lsblk
```

</details>

<details>
<summary>3. What is the size of the disk <b>/dev/vdd</b>?</summary>

</br>Look at the `SIZE` column in the `lsblk` output. The answer is `2GB`.

</details>

<details>
<summary>4. What is the major number for the devices beginning with <b>vd</b>?</summary>

</br>Look at the `MAJ:MIN` column in the `lsblk` output. The major number is the part before the colon, `252`.

</details>

<details>
<summary>5. How many maximum partitions (primary or extended) can an MBR have?</summary>

</br>`4`

</details>

<details>
<summary>6. How many partitions does the disk <b>/dev/vda</b> have currently?</summary>

</br>Count the lines with `part` in the `TYPE` column. The answer is `3` (`vda1`, `vda14` and `vda15`).

```bash
lsblk /dev/vda
```

</details>

<details>
<summary>7. Create a GPT partition called <b>vde1</b> of size <b>500M</b> on the disk <b>/dev/vde</b></summary>

</br>Use `gdisk`, which creates GPT partitions.

```bash
sudo gdisk /dev/vde
```

Answer its prompts like this:

1. `n` to create a new partition.
1. Press `ENTER` to accept partition number 1.
1. Press `ENTER` to accept the default first sector.
1. `+500M` for the last sector. This sets the size.
1. Press `ENTER` to accept the default type, Linux filesystem.
1. `w` to write the changes.
1. `y` to confirm.

Check the result:

```bash
lsblk /dev/vde
```

</details>
