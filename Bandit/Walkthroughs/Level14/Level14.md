# Bandit Level 14 - 15

> **Level Goal:** The password for the next level can be retrieved by submitting the password of the current level to port 30000 on localhost.

Commands you may need to solve this level:

```bash
ssh, telnet, nc, openssl, s_client, nmap
```

---

## Connection Details

| Field    | Value |
| -------- | -------------------------------------------------------------- |
| Host     | `bandit.labs.overthewire.org` |
| Port     | `2220` |
| Username | `bandit14` |
| Password | **Found in [Bandit Level 13 → Level 14](../Level13/Level13.md)** |

---

## Commands Used

- `ssh` — Connects securely to the remote machine.
- `exit` — Closes the SSH session.
- `nmap -p [port] [host]` — Scans a specific port on a target host.
- `nmap -sV [host]` — Attempts to identify the services and versions running on open ports.
- `nc [OPTIONS] [destination] [port]` — Establishes a TCP/UDP connection to a destination.
- `nc -v [destination] [port]` — Establishes a connection with verbose output.
- `ss` — Displays socket information.
- `netstat` — Displays network connections and statistics.

---

## Solution

### Step 1 — Connect to the Server

If you haven't used SSH before, see [How to connect to the server](../../sshConnection_guide.md.md) for a full explanation.

~~~ bash
ssh bandit14@bandit.labs.overthewire.org -p 2220
~~~

Use the password you found at the end of [Bandit Level 12 → Level 13](../Level13/Level13.md) or private key.

<img src = ../../Assets/LVL14/Image1.png>

---

## Understanding the level's goal

> The password for the next level can be retrieved by submitting the password of the current level to **port 30000 on localhost**.

We need to find a way to send the password of Bandit14 to port 30000 on localhost, which would be the `127.0.0.1:30000` socket.

In case you don't know what localhost is, it's a reserved hostname with a loopback IP address.

This means that it's an IP address reserved by the operating system of a machine, which points back to the local machine itself. This follows the IETF RFC 6761 standard from 2013. All `127.x.x.x/8` addresses are theoretically loopback addresses, but in practice, `127.0.0.1` is considered the actual loopback address, known as 'localhost'. This is because although Windows and most Linux systems recognize `127.x.x.x/8` as loopback addresses, not all operating systems do, such as macOS or BSD. Also, many firewalls and applications only recognize `127.0.0.1` as the only localhost address.

#### Understanding ports

This level asks us to send the password of the `bandit14` user, which we already know from the previous level is stored in `/etc/bandit_pass/bandit14`, to a localhost port.

In case you didn't know, a network port is the mechanism used to allow a device to establish multiple connections with other devices, so that network packets can use these logical port numbers to identify the service that is waiting to receive information inside the device.

An IP address identifies a device B and the network it's connected to, so that a packet sent by A can be routed towards it if the network topology allows it.

A port identifies a logical door inside a device through which processes can listen and receive information.

We have a total of 65,536 ports, of which those below 1024 are reserved by the operating system for "well-known" protocols, which is why they're called 'Well-Known Ports'. These include ports such as `53 (DNS)`, `22 (SSH)`, `80 (HTTP)` or `443 (HTTPS)`.

Between 1024 and 49151, we have the registered ports, which can be used by any application. For example, `3306 (MySQL & MariaDB default port)`, or Bandit's default port (`2220`). These are ports that certain services and applications normally use, but it depends on the configuration of the administrator or programmer managing the service. A server may have these ports configured, but it doesn't necessarily have to. They aren't completely standardized ports like the *Well-Known Ports*.

Finally, the port range from 49152 to 65535 is known as the *Ephemeral Port Range*. Since this is the unregistered range, the operating system normally uses it to assign ports to connections.

For example, the operating system opens a connection using an ephemeral port on your computer when you want to communicate with an HTTPS server on its port 443 while browsing a website. As such, you'd be opening a socket: a logical connection opened by the operating system, made up of the transport protocol, source/destination IP addresses and ports, among other things.

You can see the sockets that are currently open on your computer using `netstat` on Windows and `ss` on Linux.

### Getting the password

First, I tried scanning localhost on port 30000 using **nmap** to identify the port's state and the service running behind it. The scan reported TCP port 30000 as open and associated it with `ndmps`.

After some research on this service to find a suitable tool to communicate with it directly, I couldn't find a practical solution for doing so.

```bash
## 'localhost' is the same as IP 127.0.0.1
bandit14@bandit:~$ nmap -p 30000 localhost
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-08 06:55 +0000
Nmap scan report for localhost (127.0.0.1)
Host is up (0.000026s latency).
Other addresses for localhost (not scanned): ::1

PORT      STATE SERVICE
30000/tcp open  ndmps

Nmap done: 1 IP address (1 host up) scanned in 0.05 seconds
```

Even after I successfully got the next level's password, I wanted to be 100% sure about which service was running behind `30000/tcp`, so I tried an Nmap service scan.

I hadn't tried this before because it was taking so long, probably because `nmap` couldn't recognize some services and be 100% sure about their identification.

The service version scan output was this:

```bash
## verifying service identification
bandit14@bandit:~$ nmap -sV localhost
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-08 06:56 +0000
Nmap scan report for localhost (127.0.0.1)
Host is up (0.000091s latency).
Other addresses for localhost (not scanned): ::1
Not shown: 993 closed tcp ports (conn-refused)
PORT      STATE SERVICE          VERSION
22/tcp    open  ssh              OpenSSH 10.2p1 (protocol 2.0)
1111/tcp  open  lmsocialserver?
1840/tcp  open  ssl/netopia-vo2?
4321/tcp  open  rwhois?
8000/tcp  open  http-alt?
30000/tcp open  ndmps?
50001/tcp open  unknown
4 services unrecognized despite returning data. If you know the service/version, please submit the following fingerprints at https://nmap.org/cgi-bin/submit.cgi?new-service :
==============NEXT SERVICE FINGERPRINT (SUBMIT INDIVIDUALLY)==============
SF-Port1111-TCP:V=7.98%I=7%D=12/8%Time=6B17AA27%P=x86_64-pc-linux-gnu%r(RP
SF:CCheck,4,"H\xda\x9cP")%r(SSLSessionReq,8,"\xa8\x03\x0f\xaf\xbcy\0\xd3")
SF:%r(TerminalServerCookie,4,"\x7f\x9e\xfb\xb9")%r(TLSSessionReq,C,"\xce\x
SF:1a\xb9y\(\xc8e\xc6\xb1\x8a\x9f\x8f")%r(Kerberos,C,"0\xb2\x94\xa1N\xcbo\
SF:xcd\xb8\xcb\xb0\xdc")%r(SMBProgNeg,10,"'{\xd1\xc9\xa7\xcfA\xb1\xd5\\\xf
SF:c\x1aD\xbe\xdd\x84")%r(FourOhFourRequest,4,"\x93T\x8d/")%r(LDAPSearchRe
SF:q,4,"6\xa5\x9e\xd4")%r(SIPOptions,18,"\|\xabq\(x\xcf\xb0\xf6\xdbh\xbf;2
SF:Q\xcf3\xac\xed\x82\xdd~\xc5\xbe\x10")%r(NotesRPC,4,"\x8e\x034:")%r(WMSR
SF:equest,10,",\xa3\x87@m\]H\xf3\xda2\x8eT\xbc\x86U1")%r(oracle-tns,8,"\xb
SF:5\x0b\x90\x03s\xc4\xb6\xac")%r(ms-sql-s,4,"\x1b\xfb\xe6\x1b")%r(giop,4,
SF:"u\?\xc8\xbd");
==============NEXT SERVICE FINGERPRINT (SUBMIT INDIVIDUALLY)==============
SF-Port4321-TCP:V=7.98%I=7%D=12/8%Time=6B17AA21%P=x86_64-pc-linux-gnu%r(NU
## and more random stuff like this
```

As you can see in `30000/tcp`, Nmap wasn't really sure of the service that was running behind it. And that's what the question mark (`?`) in `30000/tcp open ndmps?` actually means.

But instead of trying to communicate with a service that I wasn't even sure was running on `30000/tcp`, I started to look for a tool that would let me communicate with the actual TCP port via a TCP connection. And the perfect tool for doing so was **netcat** (`nc`).

> *Netcat (nc)* is a Linux utility used to perform TCP/UDP connections on a system. It allows you to send packets, open connections and sockets, listen on ports, etc. It's extremely useful in system administration, cybersecurity and other IT fields.

The syntax of `nc` is `nc [OPTIONS] [destination, ip] [port]`, and my way to solve the level was by sending the entire file through the network, because it contains the actual Bandit14 password, it's the same.

```bash
bandit14@bandit:~$ nc -v localhost 30000 < /etc/bandit_pass/bandit14
Connection to localhost (127.0.0.1) 30000 port [tcp/*] succeeded!
Correct!
<password_here>
```

The flag (`nc -v`) stands for *verbose*. It's used to produce a more detailed output about the connection state.

After sending the password, I successfully received the Bandit15 password.

<img src = ../../Assets/LVL14/Image2.png>

---

## Key Takeaways

- `localhost` points to the local machine through a loopback address. It allows local processes to communicate without using an external network.
- Ports identify specific communication endpoints on a device, allowing multiple services to use the same IP address.
- `nmap -p [port] [host]` scans a specific port, while `nmap -sV [host]` attempts to identify the services running behind open ports.
- Nmap's service identification isn't always accurate. A question mark (`?`) indicates that the service identification is uncertain.
- `nc` (Netcat) can establish direct TCP/UDP connections, send data and listen on ports.
- `nc -v [destination] [port]` enables verbose output, providing additional information about the connection.
- Input redirection (`< [file]`) lets us send a file's contents through a command's standard input.

---

### Sources you may need


- **[Networking Ports - Wikipedia](https://en.wikipedia.org/wiki/Port_(computer_networking))**

- **[Netcat - Wikipedia](https://en.wikipedia.org/wiki/Netcat)**

- **[IP adresses - GeeksForGeeks (peak site)](https://www.geeksforgeeks.org/computer-science-fundamentals/what-is-an-ip-address/)**

- **[What's TCP/IP - AWS (peak site)](https://aws.amazon.com/what-is/tcp-ip/)**

- **[What's OSI Model? -  AWS](https://aws.amazon.com/es/what-is/osi-model/)**

- **[OSI Model - GeeksForGeeks](https://www.geeksforgeeks.org/computer-networks/open-systems-interconnection-model-osi/)**