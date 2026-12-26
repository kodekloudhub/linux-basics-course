# Lab - DNS

- Access Hands-On Labs here [Hands-On Labs](https://app.kodekloud.com/learn/course/the-linux-basics-course/module/beae84be-64d2-41b6-b807-575f4107dfc9/lesson/28adbe34-cbaa-4d01-86f3-3489e850f924)

<details>
<summary>1. What is the IP address of the <b>DNS Server</b> used in this system?</summary>

</br>Look for the `nameserver` line in `/etc/resolv.conf`. The answer is `10.96.0.10`.

```bash
cat /etc/resolv.conf
```

</details>

<details>
<summary>2. Which file is responsible for host file-based DNS resolution?</summary>

</br>`/etc/hosts`

</details>

<details>
<summary>3. What is the configuration file used for the DNS Server?</summary>

</br>`/etc/resolv.conf`

</details>

<details>
<summary>4. Change the DNS Server to Google's DNS which is <b>8.8.8.8</b></summary>

</br>Edit `/etc/resolv.conf` as root.

```bash
sudo vi /etc/resolv.conf
```

Change the `nameserver` line to this, then save and exit:

```
nameserver 8.8.8.8
```

Don't use `sed -i` here. It fails with `Device or resource busy`, because it tries to replace the file instead of writing to it.

</details>

<details>
<summary>5. What is the current order utilized by the system to resolve an IP address?</summary>

</br>Look at the `hosts:` line in `/etc/nsswitch.conf`. It says `files dns`, so the answer is `/etc/hosts file then DNS Server`.

```bash
grep hosts /etc/nsswitch.conf
```

</details>

<details>
<summary>6. Change the order of resolution to the <b>DNS</b> server first and then the <b>/etc/hosts</b> file</summary>

</br>Edit `/etc/nsswitch.conf` as root.

```bash
sudo vi /etc/nsswitch.conf
```

Put `dns` before `files` on the `hosts:` line, then save and exit:

```
hosts:          dns files
```

</details>

<details>
<summary>7. Which <b>search domain</b> is configured in this system?</summary>

</br>The file changes when this question opens, so look at it again. The `search` line shows the answer, `caleston.ca`.

```bash
cat /etc/resolv.conf
```

</details>
