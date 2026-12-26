# Lab - Systemd Services

- Access Hands-On Labs here [Hands-On Labs](https://app.kodekloud.com/learn/course/the-linux-basics-course/module/35ba7692-62b1-429d-87e3-74ac7cc25061/lesson/cc017c40-50fc-4bb3-b33d-af5921946d1a)

<details>
<summary>1. Information only</summary>

</br>Some commands in this lab must be run as the `root` user. Put `sudo` in front of these, and enter Bob's password (shown in the question) if asked.

Don't reboot the lab machine, because that erases your changes.

</details>

<details>
<summary>2. What is the status of the <b>sample.service</b> unit?</summary>

</br>Look at the `Active:` line. The answer is `Inactive(dead)`.

```bash
systemctl status sample.service
```

</details>

<details>
<summary>3. Try starting the service. Does it start?</summary>

</br>No. It fails with `Unit sample.service has a bad unit file setting`.

```bash
sudo systemctl start sample.service
```

</details>

<details>
<summary>4. Why did the service start fail?</summary>

</br>`No ExecStart command defined`. The log says `Service has no ExecStart=, ExecStop=, or SuccessAction=. Refusing.` You can also see the empty `ExecStart=` in the unit file.

```bash
systemctl status sample.service
cat /etc/systemd/system/sample.service
```

</details>

<details>
<summary>5. Set the <b>ExecStart</b> to run the script <b>/bin/bash /root/sample_script.sh</b>. Once done, start the service</summary>

</br>Edit the unit file.

```bash
sudo vi /etc/systemd/system/sample.service
```

Change the `ExecStart` line in the `[Service]` section to this, then save and exit:

```
[Service]
ExecStart=/bin/bash /root/sample_script.sh
```

Reload the unit files so that `systemd` sees the change, then start the service.

```bash
sudo systemctl daemon-reload
sudo systemctl start sample.service
```

</details>

<details>
<summary>6. Inspect the status of the service now. What is the status?</summary>

</br>The answer is `Active(running)`.

```bash
systemctl status sample.service
```

</details>

<details>
<summary>7. <b>Enable</b> this service now so that it will be started automatically after a reboot for <b>multi-user.target</b></summary>

</br>The unit file already has `WantedBy=multi-user.target`, so you only need to enable it.

```bash
sudo systemctl enable sample.service
```

</details>

<details>
<summary>8. Update the service to ensure that it restarts when stopped for <b>any</b> reason. Use the <b>Restart=always</b> directive</summary>

</br>Edit the unit file.

```bash
sudo vi /etc/systemd/system/sample.service
```

Add `Restart=always` to the `[Service]` section, then save and exit:

```
[Service]
ExecStart=/bin/bash /root/sample_script.sh
Restart=always
```

Reload the unit files and restart the service.

```bash
sudo systemctl daemon-reload
sudo systemctl restart sample.service
```

</details>

<details>
<summary>9. Try and restart the service now. If you changed the unit file with a text editor, <b>systemctl</b> prints a warning. What is the fix?</summary>

</br>`Reload the Unit`. The warning appears when a unit file has changed since `systemd` last read it. You won't see it if you already ran `daemon-reload` in the previous question.

</details>

<details>
<summary>10. Reload the service unit file</summary>

</br>This makes `systemd` read the changed unit file.

```bash
sudo systemctl daemon-reload
```

</details>

<details>
<summary>11. How would you check the errors encountered earlier when the sample service did not have a valid <b>ExecStart</b> setting?</summary>

</br>`journalctl -u sample.service`. This shows the log for the service, including older messages.

```bash
sudo journalctl -u sample.service
```

</details>
