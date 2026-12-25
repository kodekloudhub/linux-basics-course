# Lab - Working with shell

Access Hands-On Labs here [Hands-On-Labs](https://app.kodekloud.com/learn/course/the-linux-basics-course/module/267dec49-c3e9-4627-b7f8-9bf9aa834e53/lesson/a9156f8a-d964-4607-8a3e-d063a50a5d7d)


<details>
<summary>1. What is the home directory for the user called bob?</summary>

</br>The home directory for a user is *normally* `/home/username`, so in this case it is `/home/bob`.

However, you can confirm the home directory for any user (say **`bob`**) with the following command:

```bash
grep bob /etc/passwd | cut -d ":" -f6
```

The `/etc/passwd` file stores for each user the home directory as well as some other details. The home directory is the 6th field in each line, where the fields are separated by `:`
</details>

<details>
<summary>2. Which of the following commands will show you your home directory?</summary>

</br>For the currently logged in user, the command `echo $HOME` will do this.

`HOME` is an environment variable that is automatically set up when a user logs in.

</details>

<details>
<summary>3. In the command <b>echo Welcome</b>, what does the word <b>Welcome</b> represent with respect to the command?</summary>

```bash
echo Welcome
```
...where `Welcome` is an argument

</details>

<details>
<summary>4. What type of command is <b>git</b>?</summary>

</br>To determine the type of a command, we use the `type` command with its `-t` option. It tells us which of the four possibilities is the correct one.

```bash
type -t git
```

In this case the answer  is `file` since `git` is a binary executable ( a `.exe` in Windows) stored on the disk.

</details>

<details>
<summary>5. Now, let's create some directories...</summary>

</br>Here, we are being asked to create a directory `structure` which means one or more directories in a group. The diagram shows `birds` *beneath* `bob` so it's simply

```bash
mkdir /home/bob/birds
```

</details>

<details>
<summary>6. Next, create the directories <b>/home/bob/fish/salmon</b>. Use the <b>-p</b> option to create both directories in one go</summary>

</br>`-p` means "create directories recursively". Without this, the following command would fail because `fish` doesn't exist yet. With it, `fish` will be created, then `salmon` beneath it.

```bash
   mkdir -p /home/bob/fish/salmon
```

</details>

<details>
<summary>7. Now create all the remaining directories as per the diagram below.</summary>

</br>Here we make extensive use of the `-p` argument, and create all the directories in the bottom row of the diagram, which implicitly creates those in the middle row.

```bash
mkdir -p /home/bob/mammals/elephant
mkdir -p /home/bob/mammals/monkey
mkdir -p /home/bob/birds/eagle
mkdir -p /home/bob/reptile/snake
mkdir -p /home/bob/reptile/frog
mkdir -p /home/bob/amphibian/salamander
```

</details>

<details>
<summary>8. Moving along. Lets now move the directory called <b>frog</b> from <b>reptile</b> to the directory <b>amphibian</b></summary>
</br>...because frogs aren't reptiles!

To rename or move files or directories we make use of the `mv` command. Here we move `frog` *into* `amphibian`.

```bash
mv /home/bob/reptile/frog /home/bob/amphibian
```

</details>

<details>
<summary>9. Next, rename the directory <b>snake</b> to <b>crocodile</b></summary>

</br>To rename or move files or directories we make use of the `mv` command. Here we rename `snake` *to* `crocodile`.

```bash
mv /home/bob/reptile/snake /home/bob/reptile/crocodile
```

</details>

<details>
<summary>10. Finally, delete the directory called <b>reptile</b> along with its contents.</summary>

</br>To delete files and/or directories, we use the `rm` command. When used with `-r` it recursively deletes the contents of any given directory. Take extreme care with this option. It is possible to blow up an entire system if run from the wrong place!

```bash
rm -r /home/bob/reptile
```

</details>
