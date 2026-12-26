# Lab - SSH and SCP

- Access Hands-On Labs here [Hands-On Labs](https://app.kodekloud.com/learn/course/the-linux-basics-course/module/6c7e1a9b-9ecc-43c5-9dce-8031ab5d3fe2/lesson/7081919d-0761-4d44-b3c7-77fc55af349a)

<details>
<summary>1. Which port number does the <b>SSH</b> service use by default?</summary>

</br>`22`

</details>

<details>
<summary>2. If you run <b>ssh devapp01</b> in the terminal, which user are you using to connect to the server?</summary>

</br>`bob`. If you don't give a username, `ssh` uses the name of the user you are logged in as.

</details>

<details>
<summary>3. Information only</summary>

</br>The next questions set up password-less SSH from Bob's laptop to `devapp01`.

</details>

<details>
<summary>4. Generate the SSH key-pair using the <b>ssh-keygen</b> command in the <b>caleston-lp10</b> server. Key Type - <b>RSA</b></summary>

</br>Press `ENTER` at each prompt to accept the default file and leave the passphrase empty.

```bash
ssh-keygen -t rsa
```

</details>

<details>
<summary>5. The public key created using the previous command is:</summary>

</br>`/home/bob/.ssh/id_rsa.pub`. The other file, `id_rsa`, is the private key, which you should never share.

</details>

<details>
<summary>6. Copy the public key to the target server <b>devapp01</b></summary>

</br>Type `yes` if asked whether to continue connecting, then enter Bob's password (shown in the question).

```bash
ssh-copy-id bob@devapp01
```

</details>

<details>
<summary>7. Which file on the target server is the public key copied in to?</summary>

</br>`/home/bob/.ssh/authorized_keys`

You can look at it on `devapp01`. You shouldn't be asked for a password now.

```bash
ssh devapp01 cat /home/bob/.ssh/authorized_keys
```

</details>

<details>
<summary>8. Copy the file <b>/home/bob/caleston-code.tar.gz</b> from Bob's laptop to the server <b>devapp01</b></summary>

</br>Use `scp`. The `~/` after the colon means Bob's home directory on `devapp01`.

```bash
scp /home/bob/caleston-code.tar.gz devapp01:~/
```

</details>
