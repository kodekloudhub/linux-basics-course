# Lab - IPTABLES

- Access Hands-On Labs here [Hands-On Labs](https://app.kodekloud.com/learn/course/the-linux-basics-course/module/6c7e1a9b-9ecc-43c5-9dce-8031ab5d3fe2/lesson/d835b38b-75b7-4b75-b584-27730770db75)

<details>
<summary>1. Information only</summary>

</br>In this lab you use `iptables` to control network traffic to and from two servers. You start as `bob` on the laptop `caleston-lp10` and use SSH to reach the servers. The `iptables` commands must be run as the `root` user.

</details>

<details>
<summary>2. Information only</summary>

</br>The machines in this lab are:

* `caleston-lp10` - Bob's laptop
* `devapp01` - the web server
* `devdb01` - the database server
* `caleston-repo-01` - the software repository

Their IP addresses change each time you start the lab. Use the ones shown in the questions, or look one up by name:

```bash
getent hosts devapp01
```

</details>

<details>
<summary>3. Install <b>iptables</b> on both <b>devapp01</b> and <b>devdb01</b></summary>

</br>Connect to `devapp01` and switch to a root shell. Enter Bob's password (shown in the question) when asked.

```bash
ssh bob@devapp01
sudo -s
```

Install `iptables` and check that it works.

```bash
apt update
apt install -y iptables
iptables --version
```

Then connect to `devdb01` and run the same install commands there. Open a second terminal for this, or type `exit` twice to return to the laptop first.

```bash
ssh bob@devdb01
sudo -s
```

</details>

<details>
<summary>4. Check if there are any existing <b>iptables</b> rules configured on either <b>devapp01</b> or <b>devdb01</b></summary>

</br>Run this on both servers. No rules are listed under any of the chains, so the answer is `NO`.

```bash
sudo iptables -L
```

</details>

<details>
<summary>5. On <b>devapp01</b>, add incoming firewall rules to permit <b>SSH</b> and <b>HTTP</b> connections from Bob's laptop</summary>

</br>Run these in the root shell on `devapp01`. Replace `<laptop-ip>` with the IP address shown in the question.

```bash
iptables -A INPUT -p tcp -s <laptop-ip> --dport 22 -j ACCEPT
iptables -A INPUT -p tcp -s <laptop-ip> --dport 80 -j ACCEPT
```

</details>

<details>
<summary>6. On <b>devapp01</b>, permit outgoing access to port <b>5432</b> on <b>devdb01</b> and port <b>80</b> on <b>caleston-repo-01</b>. Block all other outgoing traffic to <b>HTTP</b> (port 80) and <b>HTTPS</b> (port 443)</summary>

</br>Rules are checked from top to bottom and the first match is used, so add the `ACCEPT` rules before the `DROP` rules. Replace `<devdb01-ip>` and `<repo-ip>` with the IP addresses shown in the question.

```bash
iptables -A OUTPUT -p tcp -d <devdb01-ip> --dport 5432 -j ACCEPT
iptables -A OUTPUT -p tcp -d <repo-ip> --dport 80 -j ACCEPT
iptables -A OUTPUT -p tcp --dport 80 -j DROP
iptables -A OUTPUT -p tcp --dport 443 -j DROP
```

Check the order of the rules:

```bash
iptables -L OUTPUT -n
```

</details>

<details>
<summary>7. On <b>devapp01</b>, add an <b>OUTPUT</b> rule at the top of the chain to allow <b>HTTPS</b> (port 443) connections to <b>github.com</b></summary>

</br>Use `-I` to insert the rule at the top. `-A` would add it at the bottom, after the rule that drops HTTPS traffic.

```bash
iptables -I OUTPUT -p tcp -d github.com --dport 443 -j ACCEPT
```

Check that it is the first rule. It shows an IP address instead of the name `github.com`.

```bash
iptables -L OUTPUT -n
```

</details>
