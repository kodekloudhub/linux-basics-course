# Lab - YUM and RPM

- Access Hands-On Labs here [Hands-On Labs](https://app.kodekloud.com/learn/course/the-linux-basics-course/module/7ced7d44-760f-47a8-a9bc-69971bb0ca17/lesson/56820ab6-afbf-40e9-99bd-ff9788606352)

<details>
<summary>1. Information only</summary>

</br>All the tasks in this lab run on the `centos-lab` server. Connect to it from Bob's laptop, and enter Bob's password (shown in the question) when asked. If `ssh` asks whether you want to continue connecting, type `yes`.

```bash
ssh centos-lab
```

</details>

<details>
<summary>2. Which package managers would you use on the <b>centos-lab</b> server?</summary>

</br>CentOS uses `yum` and `rpm`.

</details>

<details>
<summary>3. Use an <b>rpm</b> command to find the exact name of the <b>wget</b> package installed on the server</summary>

</br>List all the installed packages and filter the output. The answer is `wget-1.21.1-8.el9.x86_64`.

```bash
rpm -qa | grep wget
```

</details>

<details>
<summary>4. Try to install the <b>firefox</b> package file in <b>/home/bob</b> using RPM</summary>

</br>Find the package file, then try to install it. Read the output, because the next two questions ask about it.

```bash
ls /home/bob
sudo rpm -ivh /home/bob/firefox-*.rpm
```

</details>

<details>
<summary>5. Was the installation successful?</summary>

</br>No. The output starts with `error: Failed dependencies`.

</details>

<details>
<summary>6. Why did the installation fail?</summary>

</br>Dependencies not met. `rpm` does not install the other packages that `firefox` needs. It only lists the ones that are missing.

</details>

<details>
<summary>7. Use YUM to install the <b>firefox</b> package</summary>

</br>`yum` also installs the packages that `firefox` depends on. Wait until the output ends with `Complete!`.

```bash
sudo yum install firefox -y
```

</details>

<details>
<summary>8. How many software repositories are enabled for <b>YUM</b> on the server?</summary>

</br>List the enabled repositories and count them. There are `6`.

```bash
yum repolist
```

</details>

<details>
<summary>9. Which package provides the <b>tcpdump</b> command?</summary>

</br>Use `yum provides`, and choose the answer that appears in its output. This was `tcpdump-14:4.99.0-9.el9.x86_64` when we checked the lab. The output may list several versions of the package.

```bash
yum provides tcpdump
```

</details>
