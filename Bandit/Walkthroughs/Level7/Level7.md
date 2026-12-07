## Bandit Level 7-8
### Level Goal

The password for the next level is stored in the file data.txt next to the word millionth

Commands you may need to solve this level

~~~ bash
man, grep, sort, uniq, strings, base64, tr, tar, gzip, bzip2, xxd
~~~

#### Solution
~~~ bash
bandit7@bandit:~$ ls -a
.  ..  .bash_logout  .bashrc  .profile  data.txt
bandit7@bandit:~$ grep -c '' data.txt
98567
bandit7@bandit:~$ grep 'millionth' data.txt
millionth   <password_here>
~~~

#### Explanation
For this level, since I thought it would be best to use a filtering command, I decided to try **`grep`**: **it prints lines that match patterns in directories or files.**
`grep` is useful, for example, _when we want to filter lines in a file for words that indicate an error:_
~~~ bash
journalctl -xe | grep "error:\|failed:"
~~~
(the backslash '\' is an escape character that tells the shell that '|' is a pipe and not another character in the search string. The 'pipe' connects the output of one command to the input of another)

So I used it to print the line in the _data.txt_ file that matched the pattern containing the word _'milliont'_:
~~~bash
bandit7@bandit:~$ grep millionth data.txt
millionth	<password_here>
~~~

I also previously used `grep --count '' data.txt` to find out how many lines the file contained before filtering it. Although I could have skipped this step according to the instructions, I consider it good practice to do things like this beforehand so I know what I'm working with before taking action.
In this command, the `--count` (or `-c`) option returns the number of entries (when searching a file, these would be _lines_) that match the pattern we're searching for. Since the pattern is `''` (none), it prints the _total_ number of lines in the file:
~~~bash
bandit7@bandit:~$ grep -c '' data.txt
98567
~~~  

---
#### Screenshots/
<img src = "../../Assets/LVL7/image1.png">
<img src = "../../Assets/LVL7/image2.png">