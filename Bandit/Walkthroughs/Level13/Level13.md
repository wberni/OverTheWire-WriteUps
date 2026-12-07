# Bandit Level 13 - 14

> **Level Goal:** The password for the next level is stored in /etc/bandit_pass/bandit14 and can only be read by user bandit14. For this level, you don’t get the next password, but you get a private SSH key that can be used to log into the next level. Look at the commands that logged you into previous bandit levels, and find out how to use the key for this level.
If you need help with this level: a hint file can be found in the home directory.
Make sure to read the error messages as they are informative.

Commands you may need to solve this level

~~~ bash
ssh, scp, umask, chmod, cat, nc, install
~~~

---

## Connection Details

| Field    | Value                                                          |
| -------- | -------------------------------------------------------------- |
| Host     | `bandit.labs.overthewire.org`                                  |
| Port     | `2220`                                                         |
| Username | `bandit13`                                                      |
| Password | *found in [Bandit Level 12 → Level 13](../Level12/Level12.md)*     |

---

## Commands Used

- `ssh` — Connects securely to the remote machine
- `exit` — Close the SSH session
- `ls`, `ls -a` — List directory contents, including hidden files and directories
- `scp [source] [destination]` — Copies files over SSH
- `chmod [mode] [file]` — Changes file permissions
- `ssh -i [key] [user]@[host] -p [port]` — Connects using a private SSH key
- `cat [file]` — Reads and prints a file
- `grep -i [pattern]` — Filters matching lines without considering case

---

## Solution

### Step 1 — Connect to the Server

If you haven't used SSH before, see [How to connect to the server](../../sshConnection_guide.md.md) for a full explanation.

~~~ bash
ssh bandit13@bandit.labs.overthewire.org -p 2220
~~~

Use the password you found at the end of [Bandit Level 12 → Level 13](../Level12/Level12.md).

---

## Understanding the level's goal
The goal of this level is to get Bandit14's password. The password is stored in `/etc/bandit_pass/bandit14`, but only the Bandit14 user can read it. So, to get the password, we need to log in as Bandit14.

It may sound confusing, but in Level 13 we find a way to log in as Bandit14 without its password: `sshkey.private`.

#### Understanding SSH Keys
An SSH key is a secure cryptographic credential used with the SSH protocol. During login, the server sends the client a cryptographic challenge. The client can prove it has the private key that matches the server's public key, and the server then grants access.

Private keys should never be shared and need to stay on your local machine. Protecting them is just as important as protecting a password. In practice, SSH keys are more secure because an attacker would need the private key to get access. Password-based login is more exposed to brute-force attacks and phishing.

<img src = ../../Assets/LVL13/image1.png>

#### Downloading private key to access Bandit14

Now that we know what SSH keys are, we need to download Bandit14's private key. First, we identify the key's name and location. After logging into the server and running `ls`, we can see that the key is at `~/sshkey.private`.

With that information, we know we need to download the key from the server to our local machine before using it to log in as Bandit14 over SSH.

We still need a protocol that can copy the file securely over SSH, and if you do a bit of research, you'll quickly come across **SCP**.

##### OpenSSH Secure Copy Protocol (SCP)
We can use this protocol to copy files across a network. Here's how it's defined in its man page:

> _scp_ uses the SFTP protocol over an ssh(1) connection for data transfer, and uses the same authentication and provides the same security as a login session.
>
> _scp_ will ask for passwords or passphrases if they are needed for authentication.

Modern OpenSSH `scp` can use SFTP internally, but it's mainly a convenient command-line tool for copying files over SSH. We use SCP here because it lets us copy the private key directly and is simpler than starting an interactive SFTP session.

<img src = ../../Assets/LVL13/image2.png>

The syntax of `scp` looks like this:

~~~ bash
scp [-P port] username@host:/path/[FILE] [local_destination]
~~~


~~~ bash
bandit13@bandit:~$ ls
HINT  sshkey.private
bandit13@bandit:~$ 
logout
Connection to bandit.labs.overthewire.org closed.
bernal-santino$ scp -P 2220 bandit13@bandit.labs.overthewire.org:~/sshkey.private .
                         _                     _ _ _   
                        | |__   __ _ _ __   __| (_) |_ 
                        | '_ \ / _` | '_ \ / _` | | __|
                        | |_) | (_| | | | | (_| | | |_ 
                        |_.__/ \__,_|_| |_|\__,_|_|\__|
                                                       

                      This is an OverTheWire game server. 
            More information on http://www.overthewire.org/wargames

backend: gibson-1
bandit13@bandit.labs.overthewire.org's password: 
sshkey.private                                                                                                       100% 2602     4.2KB/s   00:00    
bernal-santino$ ls | grep -i sshkey
sshkey.private
~~~

#### File permissions

After downloading the file, the next step is to log in to Bandit14 with the private key:

~~~ bash
ssh [-i identity_file = key path] username@ip-domain [-p port, optional]
~~~

If we try to run that command, SSH will refuse to use the key because its permissions are too open:

~~~ bash
bernal-santino $ ssh -i ./sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
                         _                     _ _ _   
                        | |__   __ _ _ __   __| (_) |_ 
                        | '_ \ / _` | '_ \ / _` | | __|
                        | |_) | (_| | | | | (_| | | |_ 
                        |_.__/ \__,_|_| |_|\__,_|_|\__|
                                                       

                      This is an OverTheWire game server. 
            More information on http://www.overthewire.org/wargames

backend: gibson-1
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@         WARNING: UNPROTECTED PRIVATE KEY FILE!          @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
Permissions 0640 for './sshkey.private' are too open.
It is required that your private key files are NOT accessible by others.
This private key will be ignored.
Load key "./sshkey.private": bad permissions
bandit14@bandit.labs.overthewire.org's password: 
~~~

<img src = ../../Assets/LVL13/image5.png>

Linux file permissions are a built-in access-control mechanism. One simple model for understanding them is UGO: **User, Group, and Other**.

The **User** is the owner of the file, usually the account that created it. A **Group** is a set of users that share the owning group. Every user typically has a personal group as well, so you can run `/etc/group` and look for a group with your username.

**Other** represents every other user who is neither the owner nor part of the owning group.

Each of these three groups can have **read** (`r`), **write** (`w`), and **execute** (`x`) permissions:

| Field    | Value                                                          |
| -------- | -------------------------------------------------------------- |
| **r** (Read)     | 4                                  |
| **w** (Write)     | 2                                                         |
| **x** (Execute) | 1                                                      |
| **-** | no permissions assigned                                                      |

We can inspect file permissions with `ls -l`, for example:

<img src = "../../Assets/LVL13/UGO.png">

The first part of `sshkey.private` is a sequence of 10 characters. The first character identifies the item type: `-` means a regular file, such as `sshkey.private`, while `d` means a directory.

The remaining nine characters are divided into three sets of permissions:

| Character positions | Type                                                    |
| -------- | -------------------------------------------------------------- |
| **1 - 3**| User                                  |
| **4 - 6**| Group                                                         |
| **7 - 9**| Other                                                      |

---

### Step 3 — Getting the password

For a directory with permissions `775`, the owner has read, write, and execute permissions (`4+2+1=7`), the group has the same permissions (`7`), and other users have read and execute permissions (`4+1=5`).

The error says `Permissions 0640 for './sshkey.private' are too open.` A mode of `0640` gives the owner read and write permissions (`6`), the group read permission (`4`), and no permissions to others. Even though the private key is readable only by the owner and the owner's group, it is still not private enough for SSH.

We can fix this by giving read and write permissions only to the owner:

~~~ bash
chmod 600 sshkey.private
~~~

Now SSH should accept the key.

<img src = "../../Assets/LVL13/image3.png">

btw, `chmod 700` also works. But we're never gonna 'execute' a private key, so it'd be giving permissions without sense. I use `chmod 600` because of the [principle of least privilege](https://www.cloudflare.com/learning/access-management/principle-of-least-privilege/)

Now that we're logged in as Bandit14, we can read the password from `/etc/bandit_pass/bandit14`, the location mentioned in the level goal:

~~~ bash
cat /etc/bandit_pass/bandit14
~~~

<img src = "../../Assets/LVL13/image4.png">


---

## Key Takeaways

- SSH private keys let us authenticate without a password, but the private key must stay on the local machine and should never be shared.
- `scp [source] [destination]` copies files over SSH. Use `-P [port]` when the remote server uses a port other than the default.
- SSH rejects private keys that are accessible by other users or groups. Use `chmod 600 [key]` to give read and write permissions only to the owner.