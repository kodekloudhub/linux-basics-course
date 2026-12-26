# Lab - DPKG and APT

- Access Hands-On Labs here [Hands-On Labs](https://app.kodekloud.com/learn/course/the-linux-basics-course/module/7ced7d44-760f-47a8-a9bc-69971bb0ca17/lesson/b9c358c8-f8dc-4db3-b3c1-397f2960b9d2)

<details>
<summary>1. Information only</summary>

</br>Several commands in this lab must be run as the `root` user. Put `sudo` in front of these, and enter Bob's password (shown in the question) when asked.

</details>

<details>
<summary>2. Which package manager would you use on a Debian-based distro?</summary>

</br>Debian-based distros use `dpkg`.

</details>

<details>
<summary>3. Try to install the <b>firefox</b> package from <b>/root/firefox.deb</b></summary>

</br>Use `dpkg` with the `-i` (install) option. Read the output, because the next two questions ask about it.

```bash
sudo dpkg -i /root/firefox.deb
```

</details>

<details>
<summary>4. Was the installation successful?</summary>

</br>No. The output ends with `Errors were encountered while processing: firefox`.

</details>

<details>
<summary>5. Why did it fail?</summary>

</br>Dependencies not met. `dpkg` does not install the other packages that `firefox` needs. It only lists the ones that are missing.

</details>

<details>
<summary>6. Use <b>apt</b> to install <b>firefox</b> from the downloaded file</summary>

</br>Refresh the package index first, then give `apt` the full path to the file. Unlike `dpkg`, `apt` also installs the dependencies.

```bash
sudo apt update
sudo apt install -y /root/firefox.deb
```

Don't use `apt install firefox` here. On this Ubuntu release, that package is for the Firefox snap, which the lab does not use.

</details>

<details>
<summary>7. What is the correct package name for the <b>Chromium</b> browser?</summary>

</br>Search for it with `apt search`. The answer is `chromium-browser`. You only need the name, so don't install it.

```bash
apt search chromium
```

</details>

<details>
<summary>8. Remove the <b>firefox</b> browser from the system</summary>

</br>Use `apt remove`.

```bash
sudo apt remove -y firefox
```

</details>
