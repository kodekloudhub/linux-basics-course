# Lab - VI Editor

- Access Hands-On Labs here [Hands-On Labs](https://app.kodekloud.com/learn/course/the-linux-basics-course/module/8587333b-3a93-4eb5-8d3f-13c4a3435d1b/lesson/cb6edc41-01c4-4667-854f-95b8e7ab68ad)

<details>
<summary>1. What is the default editor configured in the lab?</summary>

</br>Run this command and look at the line `link currently points to`. It shows that the default editor is `Vim`.

```bash
update-alternatives --display editor
```

</details>

<details>
<summary>2. What is the command for the <b>Vim</b> text editor to open a file?</summary>

</br>`vi` or `vim`, followed by the name of the file.

</details>

<details>
<summary>3. What are the operation modes in the vi editor?</summary>

</br>`All are correct`. The modes are command mode, insert mode and last line mode.

</details>

<details>
<summary>4. What is the default mode of the editor after you open a file with the vi editor?</summary>

</br>`Command Mode`

</details>

<details>
<summary>5. Which of the following statements about switching operation modes in vi is incorrect?</summary>

</br>The incorrect statement is `Press capital letter T to switch to insert mode from command mode`. Use lowercase `i` to do that.

</details>

<details>
<summary>6. Which of the following statements about the exit commands is correct?</summary>

</br>`All are correct`

* `:w` saves the file and lets you continue editing.
* `:wq` saves the file and exits.
* `:q!` exits without saving your changes.

</details>

<details>
<summary>7. Information only</summary>

</br>Create the file `kodekloud.txt` in vi by following the steps given, then press `OK`.

</details>

<details>
<summary>8. What is the command to copy a line in the vi editor?</summary>

</br>`yy`

</details>

<details>
<summary>9. Which of the following statements about vi commands is incorrect?</summary>

</br>The incorrect statement is `dd - Highlight a line`. `dd` deletes (cuts) a line.

</details>

<details>
<summary>10. Identify the option with the correct actions matched to the commands in the vi editor.</summary>

</br>`A and B`. `u` undoes a change and `Ctrl+R` redoes it.

</details>

<details>
<summary>11. Open <b>/home/bob/testfile.txt</b> in the vi editor and move line 9 (<b>you found me</b>) so that it becomes line 5.</summary>

</br>Open the file.

```bash
vi /home/bob/testfile.txt
```

Now type the following in command mode. Note that the `G` and `P` are capital letters.

1. `9G` to go to line 9.
1. `dd` to cut the line.
1. `5G` to go to line 5.
1. `P` to paste the line above the current line.
1. `:wq` and press `Enter` to save the file and exit.

</details>

<details>
<summary>12. Delete the first three lines in <b>/home/bob/testfile.txt</b>.</summary>

</br>Open the file.

```bash
vi /home/bob/testfile.txt
```

Now type the following in command mode.

1. `gg` to go to the first line.
1. `3dd` to delete three lines.
1. `:wq` and press `Enter` to save the file and exit.

</details>
