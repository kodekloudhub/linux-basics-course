# Lab - Working With Shell Part - II

- Access Hands-On Labs here [Hands-On Labs](https://app.kodekloud.com/learn/course/the-linux-basics-course/module/8587333b-3a93-4eb5-8d3f-13c4a3435d1b/lesson/21373a62-f99f-4f15-82be-563ed55f5830)

<details>
<summary>1. Information only</summary>

</br>This explains how to use `sudo`. Read it, then press `Ok`.

</details>

<details>
<summary>2. Create a tar archive (tarball) of the directory <b>/home/bob/reptile/snake/python</b> and compress it using <b>gzip</b>. The compressed tar file should be available at <b>/home/bob/python.tar.gz</b>.</summary>

</br>Create the archive first, then compress it.

```bash
tar -cf /home/bob/python.tar /home/bob/reptile/snake/python
gzip /home/bob/python.tar
```

</details>

<details>
<summary>3. Extract the compressed file <b>eaglet.dat.gz</b>, located under <b>/home/bob/birds/eagle</b>, in the same location.</summary>

</br>`gunzip` replaces the compressed file with the extracted one.

```bash
gunzip /home/bob/birds/eagle/eaglet.dat.gz
```

</details>

<details>
<summary>4. A file called <b>caleston-code</b> has been copied somewhere inside the <b>/opt</b> directory. Can you find it?</summary>

</br>Search for it by name. The answer is the directory that contains the file, `/opt/test/test123/caleston/`.

```bash
sudo find /opt -name caleston-code
```

</details>

<details>
<summary>5. Find the location of the file called <b>dummy.service</b> within <b>/etc</b> and redirect its absolute path to the file <b>/home/bob/dummy-service</b>.</summary>

</br>Find the file, then use `echo` and the redirect operator `>` to save its path.

```bash
sudo find /etc -name dummy.service
echo /etc/systemd/system/dummy.service > /home/bob/dummy-service
```

</details>

<details>
<summary>6. Find the file under the <b>/etc</b> directory that contains the string <b>172.16.238.197</b>. Save the answer using the absolute path in the file <b>/home/bob/ip</b>.</summary>

</br>`-r` searches all the files in a directory, and `-l` prints only the path of each file that matches.

```bash
sudo grep -rl 172.16.238.197 /etc/ > /home/bob/ip
```

</details>

<details>
<summary>7. Create a new file at the path <b>/home/bob/file_with_data.txt</b> with a single line of text: <b>a file in my home directory</b>. Make use of the redirect operator.</summary>

</br>Use `echo` with the redirect operator `>`.

```bash
echo "a file in my home directory" > /home/bob/file_with_data.txt
```

</details>

<details>
<summary>8. Run the command <b>python3 /home/bob/my_python_test.py</b> and redirect the standard error to the file <b>/home/bob/py_error.txt</b>.</summary>

</br>`2>` redirects standard error only. The message that the script prints still appears on the screen.

```bash
python3 /home/bob/my_python_test.py 2> /home/bob/py_error.txt
```

</details>

<details>
<summary>9. Without extracting the file <b>/usr/share/man/man1/tail.1.gz</b> on disk, read its contents and redirect the decompressed text to a file called <b>/home/bob/pipes</b>.</summary>

</br>`zcat` prints the decompressed contents and leaves the original file as it is.

```bash
zcat /usr/share/man/man1/tail.1.gz > /home/bob/pipes
```

</details>
