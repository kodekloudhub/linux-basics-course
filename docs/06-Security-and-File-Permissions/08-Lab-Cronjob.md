# Lab - Cronjob

- Access Hands-On Labs here [Hands-On Labs](https://app.kodekloud.com/learn/course/the-linux-basics-course/module/6c7e1a9b-9ecc-43c5-9dce-8031ab5d3fe2/lesson/26ebbe33-1bea-489e-b5e5-2101d0664ad1)

<details>
<summary>1. Which command is used to list all the cron jobs created for a user?</summary>

</br>`crontab -l`

</details>

<details>
<summary>2. How many cron jobs are currently scheduled for <b>bob</b>?</summary>

</br>Each line is one job. The answer is `6`.

```bash
crontab -l
```

</details>

<details>
<summary>3. How about now? How many cron jobs are scheduled for the <b>root</b> user?</summary>

</br>Use `sudo` to see root's cron jobs instead of Bob's. The answer is `1`.

```bash
sudo crontab -l
```

</details>

<details>
<summary>4. Which command/script is run at <b>11 minutes past 11 PM</b> every <b>Tuesday</b>?</summary>

</br>The five fields at the start of each job are:

1. Minute
1. Hour, from 0 to 23
1. Day of the month
1. Month
1. Day of the week, where 0 is Sunday

So 11:11 PM every Tuesday is `11 23 * * 2`. The answer is `/usr/local/bin/system-identifier.sh`.

```bash
crontab -l
```

</details>

<details>
<summary>5. Add a cron job for the user <b>bob</b> that runs the script <b>/usr/local/bin/last-reboot.sh</b> on the <b>first day of every month at 6 AM</b></summary>

</br>Edit Bob's crontab. Don't use `sudo`, because that edits root's crontab. If asked to select an editor, choose `2` for `vim` or `1` for `nano`.

```bash
crontab -e
```

Add this line at the end, then save and exit:

```
0 6 1 * * /usr/local/bin/last-reboot.sh
```

</details>

<details>
<summary>6. When will the script <b>/usr/local/bin/system-troubleshooter.sh</b> be run?</summary>

</br>Its schedule is `11 23 * 2 *`. The `2` is in the month field, so the answer is `11 minutes past 11 PM on all days in the month of February`.

```bash
crontab -l
```

</details>

<details>
<summary>7. Update the cron job for the script <b>/usr/local/bin/system-debugger.sh</b> so it runs every half hour, at minute <b>0</b> and minute <b>30</b></summary>

</br>Edit Bob's crontab again.

```bash
crontab -e
```

Change the line for `system-debugger.sh` to this, then save and exit:

```
0,30 * * * * /usr/local/bin/system-debugger.sh
```

</details>
