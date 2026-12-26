# Lab - Network Basics

- Access Hands-On Labs here [Hands-On Labs](https://app.kodekloud.com/learn/course/the-linux-basics-course/module/beae84be-64d2-41b6-b807-575f4107dfc9/lesson/3441cb4f-d69b-44da-a9ff-262e5d6903dc)

<details>
<summary>1. Which IP addresses are assigned to Bob's Laptop on its primary network interfaces?</summary>

</br>Use `ip addr`. Look for the `inet` address that is not on the loopback interface (`lo`). It is different each time you start the lab.

```bash
ip addr
```

</details>

<details>
<summary>2. What is the name of the interface that has the IPs (from the previous question) address assigned?</summary>

</br>The answer is `eth0`. `ip addr` shows it as `eth0@if` followed by a number, but the name is only the part before the `@`.

</details>

<details>
<summary>3. What is the <b>default</b> gateway configured in the system?</summary>

</br>Look at the line that starts with `default`. The answer is `169.254.1.1`.

```bash
ip route
```

</details>

<details>
<summary>4. Inspect the interface eth0 on <b>caleston-lp10</b>, is it UP?</summary>

</br>Yes. The output includes `state UP`.

```bash
ip link show eth0
```

</details>

<details>
<summary>5. Which command is used to <b>list and modify</b> network interfaces on a Linux host?</summary>

</br>`ip link`

</details>

<details>
<summary>6. Which command is used to <b>view the IP addresses</b> assigned to network interfaces on a Linux host?</summary>

</br>`ip addr`

</details>

<details>
<summary>7. Which command is used to <b>add a new entry</b> to the kernel routing table?</summary>

</br>`ip route add`

</details>

<details>
<summary>8. What is the <b>primary role</b> of a router in a network?</summary>

</br>To connect two or more different networks together.

</details>

<details>
<summary>9. What does a <b>0.0.0.0</b> entry in the <b>Gateway</b> field of a routing table mean?</summary>

</br>No gateway is needed to reach that destination. It is on a network that the host is directly connected to.

</details>

<details>
<summary>10. IP address changes made with <b>ip addr add</b> are lost after a system restart. Where must you save these settings to make them <b>persistent</b>?</summary>

</br>`/etc/network/interfaces`

This is the file for the classic Debian/Ubuntu setup shown in the lecture. The lab machine doesn't use it, so you won't find it there.

</details>

<details>
<summary>11. Which of the following best describes the <b>limitation of a switch</b> in networking?</summary>

</br>A switch can only deliver packets to hosts within the same network. You need a router to reach other networks.

</details>

<details>
<summary>12. How many network interfaces (including loopback) are currently listed on <b>caleston-lp10</b>?</summary>

</br>The answer is `2`: `lo` and `eth0`. Count the interfaces instead of reading the last number, because the numbers may not be consecutive.

```bash
ip link
```

</details>

<details>
<summary>13. Which keyword can be used <b>in place of 0.0.0.0</b> when specifying a catch-all destination in a routing table entry?</summary>

</br>`default`

</details>
