## Bandit Level 12 - 13

> **Level Goal:** The password for the next level is stored in `data.txt`, which is a hexdump of a file that has been repeatedly compressed. For this level, it may be useful to create a working directory under `/tmp`. Use `mkdir` with a hard-to-guess name, or simply run `mktemp -d`. Then copy the data file with `cp` and rename it with `mv` (check the man pages).

Commands you may need to solve this level

~~~ bash
grep, sort, uniq, strings, base64, tr, tar, gzip, bzip2, xxd, mkdir, cp, mv, file
~~~

---

## Connection Details

| Field    | Value                                                          |
| -------- | -------------------------------------------------------------- |
| Host     | `bandit.labs.overthewire.org`                                  |
| Port     | `2220`                                                         |
| Username | `bandit12`                                                      |
| Password | *found in [Bandit Level 11 → Level 12](../Level11/Level11.md)*     |

---

## Commands Used

- `ssh` — Connects securely to the remote machine
- `exit` — Close the SSH session
- `ls`, `ls -a` — List directory contents, including hidden files and directories
- `file` — Displays information about a file type, such as ASCII text or binary data
- `wc -l` — Counts the lines in a file
- `cp [source] [destination]` — Copies files
- `xxd -r` — Converts a hexdump into binary data
- `mv [source] [destination]` — Moves or renames files
- `gzip/bzip2 -d [FILE]` — Decompresses files with gzip or bzip2
- `mktemp -d` — Creates a temporary directory under `/tmp`

---

## Solution

### Step 1 — Connect to the Server

If you haven't used SSH before, see [How to connect to the server](../../sshConnection_guide.md) for a full explanation.

~~~ bash
ssh bandit12@bandit.labs.overthewire.org -p 2220
~~~

Use the password you found at the end of [Bandit Level 11 → Level 12](../Level11/Level11.md).

---

### Step 2 — Enumeration

List the contents of the home directory with `ls`. We will find `data.txt`, which appears to contain text but is actually a hexdump stored in a text file. We can inspect it with the `nano` text editor, using whatever method is easiest.

~~~ bash
bandit12@bandit:~$ ls
data.txt
bandit12@bandit:~$ file data.txt && wc -l data.txt
data.txt: ASCII text
39 data.txt
bandit12@bandit:~$ nano data.txt
Unable to create directory /home/bandit12/.local/share/nano/: No such file or directory
It is required for saving/loading search history or cursor positions.
bandit12@bandit:~$ ## This is definitely a hexdump
~~~

### The hexdump inside data.txt
~~~ bash
00000000: 1f8b 0808 0106 de6a 0203 6461 7461 322e  .......j..data2.
00000010: 6269 6e00 0144 02bb fd42 5a68 3931 4159  bin..D...BZh91AY
00000020: 2653 59a8 daa2 ec00 0018 7fff ffeb d7ea  &SY.............
00000030: fffd ffdb bfd2 fbff bdff edfb af1e dfa7  ................
00000040: bffb fd77 3f9c 33eb e1fe ffff b001 3b56  ...w?.3.......;V
00000050: 6881 a680 0000 d034 0000 d034 0680 d320  h......4...4... 
00000060: 0d19 069a 0069 a0d0 000d 0343 2000 1903  .....i.....C ...
00000070: 2680 0340 00f2 8da9 8daa 1c9a 0c80 6834  &..@..........h4
00000080: 001a 0d18 8d00 6800 1a00 6819 01e8 4062  ......h...h...@b
00000090: 7a80 6832 0340 7a6a 1a34 340d 0310 1a01  z.h2.@zj.44.....
000000a0: a001 a000 194c 8068 d01a 000d 0000 d00d  .....L.h........
000000b0: 190c 9a00 0680 0d00 001e a1a3 d434 d00d  .............4..
000000c0: 0346 8d00 07a8 3d43 401e a1ea 03d4 f500  .F....=C@.......
000000d0: 680b 6480 3848 04a8 177a 2850 14ce 6f4f  h.d.8H...z(P..oO
000000e0: 1a7c 842c 2195 0a7c d3d3 bdc8 6471 d5c2  .|.,!..|....dq..
000000f0: 907f 3d3e 4721 7075 afd2 d84d beac f3bd  ..=>G!pu...M....
00000100: f75e abd3 66d7 859f 7641 e88c e6fa 17de  .^..f...vA......
00000110: 588b 67eb 37f2 4293 4b55 245a 08ce 3840  X.g.7.B.KU$Z..8@
00000120: cfe7 d4a4 0584 2c07 a5fe 7019 25eb 8d6c  ......,...p.%..l
00000130: ce6c 6028 10b8 8994 a318 84c6 2769 0633  .l`(........'i.3
00000140: 1890 98e1 2194 c4cd 48ed 17fc 5781 b243  ....!...H...W..C
00000150: a82b db82 de7f 2045 1ead 30b0 552a abaf  .+.... E..0.U*..
00000160: 673d 9750 c45c a351 a513 9976 ee1c a2d8  g=.P.\.Q...v....
00000170: 6400 a5e4 d4f0 4c54 601e 2700 156f accb  d.....LT`.'..o..
00000180: c2ac 20be a8f8 a98f a8ad c9bb 0c22 68dc  .. .........."h.
00000190: 0083 4d18 49e1 c993 fe6a 49f8 461a e054  ..M.I....jI.F..T
000001a0: 4d05 9cfc 3c8a 0e2f c706 750a 82e3 d30c  M...<../..u.....
000001b0: 20ee 4095 17c2 4efe 432f e10b d5d1 afa4   .@...N.C/......
000001c0: 34e8 69e2 8453 419d ea83 d29d 6158 fcdf  4.i..SA.....aX..
000001d0: 93e9 742d 2d4a 4ba6 a84b cd85 b687 b59f  ..t--JK..K......
000001e0: e949 2314 bdce ad3f a904 169a dce0 a65c  .I#....?.......\
000001f0: dfd1 8e89 f980 618e 87ec 8a58 11e8 0a5d  ......a....X...]
00000200: cd12 260a 9ae6 5808 72c7 8523 27c4 ea8a  ..&...X.r..#'...
00000210: f818 e755 1ee5 4063 684e b440 11ae e8ce  ...U..@chN.@....
00000220: eb61 17c1 db8f b969 b059 4f06 c803 6223  .a.....i.YO...b#
00000230: 6378 a634 30ad e9f0 0f39 4308 2559 c852  cx.40....9C.%Y.R
00000240: c6b8 1500 6d7a a3c2 ab61 ec16 b973 1128  ....mz...a...s.(
00000250: 0dff 8bb9 229c 2848 546d 5176 00b7 c66d  ....".(HTmQv...m
00000260: 4044 0200 00                             @D...
~~~

---

### Step 3 — Getting the password

Let's prepare our work area by creating a temporary directory and copying `data.txt` to `target.txt` inside it. We can then reconstruct the original binary data with `xxd -r target.txt binary`, which writes the output to a file named `binary`.

Next, use `file [FILE]` to identify the file type and determine which compression method was used. Change the file extension as needed so it can be decompressed, then repeat the process until you reach an ASCII text file (`data8.bin`) containing the password.

#### Understanding hexadecimal reconstruction

A hexdump is a way of representing a file's bytes as plain text in hexadecimal. We can create a hexdump of a compressed file and save it in a `.txt` file, but that text file is only a container for the hexadecimal characters. It is not the original file that the hexdump can reconstruct.

Each hexadecimal digit represents 4 bits (since hexadecimal has 16 possible digits, and 2⁴ = 16), so each pair of hexadecimal digits represents one byte (8 bits). The spacing and grouping in a hexdump can vary, but each pair of hexadecimal digits still represents one byte.

For example, `01b7` represents two bytes: `0x01₁₆` (`00000001₂` = `1₁₀`) and `0xb7₁₆` (`10110111₂` = `183₁₀`).

When we have a hexdump, we can reconstruct the file with `xxd -r [FILE]`. It reads the hexadecimal values and uses them to r}ebuild the bytes. At first, I tried using `awk` and `x+
 -b` to parse the hexdump text, convert its hexadecimal columns to binary, and save the result to a file, thinking that would recreate the original file. But that only converts the hexadecimal digits themselves to binary; it does not interpret each pair as the byte it represents.

For example, `0a7c` represents two bytes. Each hexadecimal digit is 4 bits, so each pair is one byte:

- The first byte is `0x0a` = `0 × 16¹ + 10 × 16⁰` = `10` = `00001010`.
- The second byte is `0x7c` = `7 × 16¹ + 12 × 16⁰` = `124` = `01111100`.

Together, the bytes are:

`00001010 01111100`

This is how the original bytes are reconstructed when we run `xxd -r`. If we instead make the same mistake I made at first, we would just convert each hexadecimal digit to its binary value, which is not the same as reconstructing the original bytes:

- `0a7c` → `0000 1010 0111 1100`

> This literally converts each hexadecimal digit to its binary value; it does not reconstruct the original bytes, so is a mistake to use it in that way.

~~~ bash
bandit12@bandit:~$ mktemp -d
/tmp/tmp.wSe4i2yaGu
bandit12@bandit:~$ cp data.txt /tmp/tmp.wSe4i2yaGu/target.txt && cd /tmp/tmp.wSe4i2yaGu
bandit12@bandit:/tmp/tmp.wSe4i2yaGu$ xxd -r target.txt binary
bandit12@bandit:/tmp/tmp.wSe4i2yaGu$ file binary
binary: gzip compressed data, was "data2.bin", last modified: Sun Oct 25 13:37:05 2026, max compression, from Unix, original size modulo 2^32 580
bandit12@bandit:/tmp/tmp.wSe4i2yaGu$ mv binary binary.gz && gzip -d binary.gz && file binary
binary: bzip2 compressed data, block size = 900k
bandit12@bandit:/tmp/tmp.wSe4i2yaGu$ mv binary binary.bz2 && bzip2 -d binary.bz2 && file binary
binary: gzip compressed data, was "data4.bin", last modified: Sun Oct 25 13:37:05 2026, max compression, from Unix, original size modulo 2^32 20480
bandit12@bandit:/tmp/tmp.wSe4i2yaGu$ mv binary binary.gz && gzip -d binary.gz && file binary
binary: POSIX tar archive (GNU)
bandit12@bandit:/tmp/tmp.wSe4i2yaGu$ mv binary binary.tar && tar -xvf binary.tar
data5.bin
bandit12@bandit:/tmp/tmp.wSe4i2yaGu$ file data5.bin
data5.bin: POSIX tar archive (GNU)
bandit12@bandit:/tmp/tmp.wSe4i2yaGu$ mv data5.bin data5.bin.tar && tar -xvf data5.bin.tar
data6.bin

bandit12@bandit:/tmp/tmp.wSe4i2yaGu$ file data6.bin
data6.bin: bzip2 compressed data, block size = 900k
bandit12@bandit:/tmp/tmp.wSe4i2yaGu$ mv data6.bin data6.bin.bz2 && bzip2 -d data6.bin.bz2
bandit12@bandit:/tmp/tmp.wSe4i2yaGu$ file data6.bin
data6.bin: POSIX tar archive (GNU)

bandit12@bandit:/tmp/tmp.wSe4i2yaGu$ mv data6.bin data6.bin.tar && tar -xvf data6.bin.tar
data8.bin

bandit12@bandit:/tmp/tmp.wSe4i2yaGu$ file data8.bin
data8.bin: gzip compressed data, was "data9.bin", last modified: Sun Oct 25 13:37:05 2026, max compression, from Unix, original size modulo 2^32 49
bandit12@bandit:/tmp/tmp.wSe4i2yaGu$ mv data8.bin data8.bin.gz && gzip -d data8.bin.gz
bandit12@bandit:/tmp/tmp.wSe4i2yaGu$ file data8.bin
data8.bin: ASCII text
bandit12@bandit:/tmp/tmp.wSe4i2yaGu$ wc -l data8.bin
1 data8.bin
bandit12@bandit:/tmp/tmp.wSe4i2yaGu$ cat data8.bin
The password is <password_here>
~~~

---

#### Screenshots

<img src = ../../Assets/LVL12/image1.png>
<img src = ../../Assets/LVL12/image2.png>
<img src = ../../Assets/LVL12/image3.png>

---

## Key Takeaways

- Hexadecimal dumps store two characters per byte, and `xxd -r` reconstructs the original binary file from those byte values.
- Hexadecimal dumps have a 'file signature' that allows us to know clearly the type of file we're working with. A PNG image, for example, always opens with 89 50 4E 47 (the bytes spell .PNG in the ASCII gutter), a JPEG starts FF D8 FF, a PDF starts 25 50 44 46 (%PDF), and a ZIP archive starts 50 4B 03 04 (PK..). 
- Use `file [FILE]` to identify a file's actual format instead of relying on its filename or extension.
- Rename compressed files with the appropriate extension before using tools such as `gzip`, `bzip2`, or `tar`.