<div align="center">
  <img src="Assets/bandit.png" alt="Bandit logo">
</div>


# What is Bandit?

[Bandit](https://overthewire.org/wargames/bandit/) is the starting wargame of OverTheWire, aimed at people who are new to Linux and security. Each level has one goal: find the password for the next level. The challenge is figuring out which tools get you there.

> **Note:** Passwords are intentionally omitted, per [OverTheWire's rules](https://overthewire.org/rules/).

---

## Quick Start

~~~ bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
~~~

<div align="center">

| Field    | Value                         |
| -------- | ----------------------------- |
| Host     | `bandit.labs.overthewire.org` |
| Port     | `2220`                        |
| Username | `bandit0`                     |
| Password | `bandit0`                     |

Never used SSH before? Start with the [connection guide](sshConnection_guide.md).

---



| Level                                    | Skills Introduced                              | Language | Status |
| ---------------------------------------- | ---------------------------------------------- | -------- | ------ |
| [Level 0 → 1](Walkthroughs/Level0/Level0.md)   | `ssh`, `-p` flag, `ls`, `cat`                  | EN       | ✅     |
| [Level 1 → 2](Walkthroughs/Level1/Level1.md)   | Files named `-`, `./` prefix                   | EN       | ✅     |
| [Level 2 → 3](Walkthroughs/Level2/Level2.md)   | Filenames with spaces, quoting and escaping    | EN       | ✅     |
| [Level 3 → 4](Walkthroughs/Level3/Level3.md)   | Hidden files, `ls -a`, `cd`                    | EN       | ✅     |
| [Level 4 → 5](Walkthroughs/Level4/Level4.md)   | `file`, glob wildcards `*`                     | EN       | ✅     |
| [Level 5 → 6](Walkthroughs/Level5/Level5.md)   | `find` by size, type and permissions           | EN       | ✅     |
| [Level 6 → 7](Walkthroughs/Level6/Level6.md)   | `find` across `/`, `2>/dev/null`               | EN       | ✅     |
| [Level 7 → 8](Walkthroughs/Level7/Level7.md)   | `grep`, searching large files                  | ES       | ✅     |
| [Level 8 → 9](Walkthroughs/Level8/Level8.md)   | `sort`, `uniq`, finding the unique line        | EN       | ✅     |
| [Level 9 → 10](Walkthroughs/Level9/Level9.md)  | `file`, `strings`, `grep`                      | EN       | ✅     |
| [Level 10 → 11](Walkthroughs/Level10/Level10.md)  | `base64`, decoding data                     | EN (extra doc in ES)         | ✅     |
| [Level 11 → 12](Walkthroughs/Level11/Level11.md)  | `Ceaser Cipher` encryption with `tr`        | EN                           | ✅     |
| [Level 12 → 13](Walkthroughs/Level12/Level12.md)  | `hexdump`, `xxd` and compression with `gzip, bzip2, tar`        | EN                           | ✅     |
| [Level 13 → 14](Walkthroughs/Level13/Level13.md)  | ssh keys, transfer files in a network with `scp`,`chmod`, octal permissions        | EN                           | ✅     |
| [Level 13 → 14](Walkthroughs/Level14/Level14.md)  | localhost & loopback, ports, sockets, network scanning w/nmap, netcat        | EN                           | ✅     |

#### **Legend:** ✅ done · ⏳ pending

---

# Notes
- Early writeups use an older format; later ones use the current format
- This is a work in progress, not totally completed. New levels will be added as I complete them

</div>
