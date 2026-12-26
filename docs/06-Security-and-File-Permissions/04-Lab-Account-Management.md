# Lab - Account Management

- Access Hands-On Labs here [Hands-On Labs](https://app.kodekloud.com/learn/course/the-linux-basics-course/module/6c7e1a9b-9ecc-43c5-9dce-8031ab5d3fe2/lesson/d7c84426-04c7-43d7-b406-06056ccdbdbe)

<details>
<summary>1. Information only</summary>

</br>Some commands in this lab must be run as the `root` user. Put `sudo` in front of these, and enter Bob's password (shown in the question) if asked.

</details>

<details>
<summary>2. What type of account does <b>Bob</b> use?</summary>

</br>`User Account`

</details>

<details>
<summary>3. Which of the following commands will show you the <b>UID</b> for a user?</summary>

</br>`id`

</details>

<details>
<summary>4. What is the <b>UID</b> for <b>bob</b>?</summary>

</br>Look at the `uid=` part of the output. The answer is `1001`.

```bash
id bob
```

</details>

<details>
<summary>5. What level of <b>sudo</b> access does <b>bob</b> have in this system?</summary>

</br>The output shows `(ALL) ALL`, so the answer is `All Permissions`.

```bash
sudo -l
```

</details>

<details>
<summary>6. Which access control file has the <b>encrypted</b> password for the users?</summary>

</br>`/etc/shadow`

</details>

<details>
<summary>7. A user called <b>chris</b> has been created. Can you find out his <b>Full Name</b>?</summary>

</br>The full name is in the fifth field of the user's line in `/etc/passwd`. The fields are separated by colons. The answer is `Chris Hunter`.

```bash
grep chris /etc/passwd
```

</details>

<details>
<summary>8. Which <b>groups</b> are <b>chris</b> part of?</summary>

</br>Look at the `groups=` part of the output. The answer is `cannon,sapphire,chris`.

```bash
id chris
```

</details>

<details>
<summary>9. What is <b>chris</b>'s <b>primary</b> group?</summary>

</br>Look at the `gid=` part of the output. The answer is `chris`.

```bash
id chris
```

</details>

<details>
<summary>10. Create a new user called <b>sarah</b>. Once done, set her password to <b>caleston321</b></summary>

</br>Create the user, then set the password. Type the new password twice when asked. Nothing appears on the screen as you type it.

```bash
sudo useradd sarah
sudo passwd sarah
```

</details>

<details>
<summary>11. Create a group called <b>john</b> with the <b>GID 1010</b>. Next create another user called <b>john</b> with <b>UID = 1010</b>, <b>primary group = john</b> and <b>login shell = /bin/sh</b></summary>

</br>Create the group first, because the user needs it.

```bash
sudo groupadd -g 1010 john
sudo useradd -u 1010 -g john -s /bin/sh john
```

Check the result:

```bash
id john
grep john /etc/passwd
```

</details>
