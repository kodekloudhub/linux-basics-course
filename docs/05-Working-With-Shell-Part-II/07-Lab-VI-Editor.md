# Lab - VI Editor

- Access Hands-On Labs here [Hands-On Labs](https://app.kodekloud.com/learn/course/the-linux-basics-course/module/8587333b-3a93-4eb5-8d3f-13c4a3435d1b/lesson/cb6edc41-01c4-4667-854f-95b8e7ab68ad)

Go to **`insert mode`**
```
Press i
```

Exit from **`insert mode`** and go to **`command mode`**
```
Press ESC
```

To **`remove`** a character
```
Move Cursor to the characters to be removed and press x to remove them
```

Change the file contents to **`Welcome to KodeKloud`** and **`save`** file.
```
Go to insert mode by pressing i and delete all content and type in new content. Once done press ESC key and go to command mode. Then type in command :w!
```

Update the port it listens on from **`80`** to **`5000`** in apache webserver.
```
Go to insert mode by pressing i and replace 80 with 5000 in line 10
```

Remove the line that starts with **`LogFormat`**.
```
Go to the line 33 and press dd (d twice) to remove the entire line.
```

To undo the previous change
```
Press u to undo previous change
```

There's a 6 hiding in the file. Find it.
```
find command /6
```

