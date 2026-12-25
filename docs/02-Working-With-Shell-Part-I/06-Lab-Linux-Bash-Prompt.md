# Lab - Linux Bash Prompt

- Access Hands-On Labs here [Hands-On Labs](https://app.kodekloud.com/learn/course/the-linux-basics-course/module/267dec49-c3e9-4627-b7f8-9bf9aa834e53/lesson/001921ff-84aa-41b4-9964-fac421eb0235)

<details>
<summary>1. What is the default shell for <b>Bob</b>?</summary>

<br>To display the shell for the current user but not necessarily the shell that is running at the moment we need to examine the `SHELL` environment variable.

```bash
echo $SHELL
```

</details>

<details>
<summary>2. Change the SHELL for Bob from bash to Bourne Shell</summary>

<br>Bob's password is `caleston123`

**Note**: - Users can change their own login shell without `sudo`. `chsh` will ask for the user's own password, i.e. Bob's

```bash
chsh -s /bin/sh
```

</details>

<details>
<summary>3. What is the value of the environment variable <b>TERM</b>?</summary>

We use the `echo` command to print the value of an environment variable. When *using* environment variables, they must be preceded by `$`

```bash
echo $TERM
```

</details>

<details>
<summary>4. Information only</summary>

</br>This explains how to use `~/.profile` to make variables and aliases persistent. Read it, then press `Ok`.

</details>

<details>
<summary>5. Create a new environment variable called <b>PROJECT=MERCURY</b> and make it persistent by adding the variable to the <b>~/.profile</b> file.</summary>

</br>Here we make use of `echo` to print something, and the append redirection operator `>>` to print the string to the end of the indicated file.

```bash
echo "export PROJECT=MERCURY" >> ~/.profile
```

</details>

<details>
<summary>6. Which of the following directories is not part of the PATH variable?</summary>

</br>For this we need to examine the PATH environment variable. The path is a list of directories separated by `:`. Three of the four options in the question will be in this result.

```bash
echo $PATH
```

To make it more legible, we could pipe this through the `tr` command to see one directory per line

```bash
echo $PATH | tr ':' '\n'
```

`tr` short for "translate" - we have translated all `:` to newlines (`\n`)

</details>

<details>
<summary>7. Set an alias called <b>up</b> for the command <b>uptime</b> and make it persistent by adding to <b>~/.profile</b> file.</summary>

</br>To create the alias, we would run `alias up=uptime`, however the question asks for it to be persistent, i.e. will be there every time Bob logs in, so we echo it to the end of his profile file with the `>>` operator.

```bash
echo alias up=uptime >> ~/.profile
```

</details>

<details>
<summary>8. Update Bob's prompt so that it displays the date as per the format below:<br>Example: <b>[Wed Apr 22]bob@caleston-lp10:~$</b><br>Make sure the change is made persistent.</summary>
</br>

1. Change the current prompt
   ```bash
   PS1='[\d]\u@\h:\w\$'
   ```
1. Make it persistent
   ```bash
   echo 'PS1="[\d]\u@\h:\w$"' >> ~/.profile
   ```

See the bash manual on [controlling the prompt](https://www.gnu.org/software/bash/manual/html_node/Controlling-the-Prompt.html).

</details>