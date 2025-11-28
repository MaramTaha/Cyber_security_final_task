# ROOTME
This challenge tests your skills in :
1-Reconnaissance
2-Web Enumeration
3-Getting a Shell
4-Privilege Escalation

## Task 2


1. scan the machine using `nmap -Pn -sV -sC <target_ip>`
        - as you can see in the picture Port 22 (SSH) and Port 80 (HTTP) are open.
        - so from this we can solve point 1,2,3 .
![img](pics/task2_1.png)

2. find hidden directories using `gobuster dir -u <url> -w <wordlist>`
        - there is two important directories `/panel`-> where you can upload file and `/upload`-> where you can see uploaded files
        - for point 5 the hidden directory is `/panel`.
![img](pics/task2_2.png)        

## Task 3
1. getting a shell 
        - first go to `etc/hosts` 
        ![img](pics/task3_3.png)
        ![img](pics/task3_2.png)
        - using `nc -lnvp 4444` to start a listener before executing the shell and prepare Netcat on your machine to catch the connection.
![img](pics/task3_4.png)
        - is browser go to `http://rootme/panel` to upload `.php` file.
        - the server blocks files ending in `.php` so create a shell.php5 file and upload it .
![img](pics/task3_5.png)
        - is browser go to `http://rootme/uploaded/shell.php5`.

        - one it catch the connection we will get shell.

![img](pics/task3_1.png)
        - search for user.txt 
        - it is in `/var/www`
        - open user.txt and take the flag.
![img](pics/task3_7.png)

## Task 4

1.Privilege Escalation
    - search for SUID files and we will find `/usr/bin/python`.
2. Exploit the SUID Binary 
        -go to the website GTFOBins and search for "Python" -> "SUID". it will give you the command to exploit it.
![img](pics/task4_1.png)
        - go to root.txt to get the flag
![img](pics/task4_2.png)

--------------------------------------
![img](pics/task1.png)
![img](pics/task2.png)
![img](pics/task3.png)
![img](pics/task4.png)
 
-----------------------------
## TryHackMe Link
[rootme](https://tryhackme.com/room/rrootme)