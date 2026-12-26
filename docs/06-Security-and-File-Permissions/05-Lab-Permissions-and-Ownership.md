# Lab - Permissions and Ownership

- Access Hands-On Labs here [Hands-On Labs](https://app.kodekloud.com/learn/course/the-linux-basics-course/module/6c7e1a9b-9ecc-43c5-9dce-8031ab5d3fe2/lesson/06e279d2-e02d-4da7-b000-907146c57a91)

<details>
<summary>1. Information only</summary>

</br>Some commands in this lab must be run as the `root` user. Put `sudo` in front of these, and enter Bob's password (shown in the question) if asked.

</details>

<details>
<summary>2. What is the permission set for the <b>owner</b> of the directory <b>/home/bob/sports</b>?</summary>

</br>Use `ls -ld` to show the directory itself.

```bash
ls -ld /home/bob/sports
```

The permissions are `drwxr-x---`. After the `d` (directory), there are three characters each for the owner, the group and others.

The owner has `rwx`, so the answer is `Full Permission - Read, Write and Execute`.

</details>

<details>
<summary>3. What is the permission set for group users for the same directory <b>sports</b>?</summary>

</br>The group has `r-x`, so the answer is `READ and EXECUTE`.

</details>

<details>
<summary>4. What are the permissions set for <b>other</b> users for the <b>sports</b> directory?</summary>

</br>Others have `---`, so the answer is `NO PERMISSIONS`.

</details>

<details>
<summary>5. Who's the owner of this directory?</summary>

</br>The third column of the `ls -ld` output is the owner, `bob`. The fourth column is the group, which is also called `bob`.

</details>

<details>
<summary>6. Update the file <b>/home/bob/sports/soccer</b> so that the group and others only have <b>read</b> and <b>execute</b> permissions</summary>

</br>The owner keeps full permissions (7), and the group and others get read and execute (5). Bob owns the file, so `sudo` isn't needed.

```bash
chmod 755 /home/bob/sports/soccer
```

</details>

<details>
<summary>7. Now, <b>add</b> back the <b>write</b> permission for group and <b>remove all</b> permission for others for the same file called <b>soccer</b></summary>

</br>You can do both in one command.

```bash
chmod g+w,o-rwx /home/bob/sports/soccer
```

`chmod 770 /home/bob/sports/soccer` gives the same result.

</details>

<details>
<summary>8. Now, change the ownership of the file called <b>soccer</b> to the <b>service account</b> called <b>mercury</b></summary>

</br>Only root can give a file to another user, so use `sudo`.

```bash
sudo chown mercury /home/bob/sports/soccer
```

</details>

<details>
<summary>9. Change the ownership for the entire <b>sports</b> directory including all the files inside to the service account <b>mercury</b></summary>

</br>Use the `-R` (recursive) flag.

```bash
sudo chown -R mercury /home/bob/sports
```

</details>
