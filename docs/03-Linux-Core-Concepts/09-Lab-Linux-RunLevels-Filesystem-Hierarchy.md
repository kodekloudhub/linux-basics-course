# Lab - Linux Kernel Modules, Boot and Filetypes

- Access Hands-On Labs here [Hands-On Labs](https://app.kodekloud.com/learn/course/the-linux-basics-course/module/19296611-5fb9-4e5d-a926-d157d3f3c3db/lesson/debf849a-b135-4b81-bb3d-2dbde5257cb0)

<details>
<summary>1. Information only</summary>

</br>Some commands in this lab need super-user privileges. Put `sudo` in front of these, and enter Bob's password (shown in the question) when asked.

```bash
sudo ls /root
```

</details>

<details>
<summary>2. What is the <b>init process</b> used by this system?</summary>

</br>Check what `/sbin/init` points to. It is a link to `systemd`.

```bash
ls -l /sbin/init
```

</details>

<details>
<summary>3. What is the <b>default systemd target</b> set in this system?</summary>

</br>Use `systemctl get-default`. The answer is `graphical.target`.

```bash
systemctl get-default
```

</details>

<details>
<summary>4. Change the target to <b>multi-user.target</b></summary>

</br>Use `systemctl set-default`, which needs `sudo`.

```bash
sudo systemctl set-default multi-user.target
```

</details>

<details>
<summary>5. What type of file is <b>firefox.deb</b> located at <b>/root</b>?</summary>

</br>Use the `file` command. It is a Debian binary package file.

```bash
sudo file /root/firefox.deb
```

</details>

<details>
<summary>6. What type of file is <b>sample_script.sh</b> located at <b>/root</b>?</summary>

</br>Use the `file` command. It is a Bash shell script.

```bash
sudo file /root/sample_script.sh
```

</details>

<details>
<summary>7. Which directory is the recommended choice for installing a new <b>third-party IDE</b>?</summary>

</br>Third-party software is usually installed under `/opt`.

</details>

<details>
<summary>8. Which directory contains the files related to the block devices that can be seen when running the <b>lsblk</b> command?</summary>

</br>Device files are located under the `/dev` directory.

In the lab, you may not see files for these block devices in `/dev`. The answer is still `/dev`.

</details>

<details>
<summary>9. What is the name of the <b>vendor</b> for the <b>Ethernet Controller</b> used in this system?</summary>

</br>Use `lshw` to list the network hardware, and look for the `vendor` line. The answer is `Intel Corporation`.

```bash
sudo lshw -class network
```

</details>
