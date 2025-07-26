## Welcome to the Jeongbogi-Prep-in-Container wiki!

**Jeongbogi** is a **syllabic acronym** commonly used in Korean, short for **정보보안기사** (*Engineer: Information Security*) — a national certification exam covering Linux, cybersecurity, and systems administration.

This project sets up a **lightweight Ubuntu container lab** for practicing Linux fundamentals and security-related command-line skills — all tailored for the **정보보안기사** certification, without the overhead of full virtual machines.

## Start the Container

```bash
ginsenglee@Ginsengs-MacBook-Air ~ % docker run -it --rm \
  --cap-add=NET_ADMIN \
  --cap-add=SYS_PTRACE \
  --security-opt seccomp=unconfined \
  ubuntu bash
````
> This command launches a disposable Ubuntu container with elevated capabilities:
>
> * `--cap-add=NET_ADMIN` enables tools like `ip`, `iptables`, and `traceroute`
> * `--cap-add=SYS_PTRACE` allows debugging tools like `strace` and `gdb`
> * `--security-opt seccomp=unconfined` disables default syscall restrictions (needed for some lower-level commands)
>
> Ideal for security exam practice without installing anything heavy.

## Install Essential Network Packages
```bash
root@48b8c0cccba8:~# apt update && apt install -y \
  iproute2 \
  iputils-ping \
  net-tools \
  traceroute \
  tcpdump \
  dnsutils \
  nmap \
  vim \
  curl \
  wget \
  netcat-openbsd \
  procps \
  lsof
```
> These tools cover networking, debugging, file inspection, and other essentials for practicing exam tasks.

## Check Shell Environment Variables

Inside the container, you can inspect key environment variables:

```bash
root@48b8c0cccba8:~# echo $SHELL
/bin/bash
root@48b8c0cccba8:~# echo $HOME
/root
root@48b8c0cccba8:~# echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
root@48b8c0cccba8:~# echo $HOSTNAME
48b8c0cccba8
```

* `$SHELL` shows the default shell program (usually bash).
* `$HOME` indicates the current user’s home directory.
* `$PATH` lists directories where the shell looks for executable files.
* `$HOSTNAME` reveals the container’s hostname, useful for network and system identification.

## What is a Shellshock?

_Shellshock_ is a critical security vulnerability discovered in 2014 that affects the **Bash shell** (Bourne Again Shell). It allows attackers to execute arbitrary commands on a system by exploiting how Bash processes environment variables.

You can simulate a vulnerable environment by crafting a malicious environment variable and triggering Bash to execute it:

```bash
env x='() { :;}; echo Vulnerable' bash -c "echo Test"
```

* If the output shows `Vulnerable` before `Test`, the Bash version is vulnerable.
* If not, the Bash version has been patched.
* Shellshock allows remote code execution on servers running vulnerable Bash versions.
* It's critical for information security engineers to understand this vulnerability for detection and mitigation.


## Learn Hard Links and Symbolic Links

Linux provides two ways to create references to files: **hard links** and **symbolic links (symlinks)**. Here's how to practice both inside your container.

### 1. Create a Test File

```bash
root@48b8c0cccba8:~# echo "Hello World!" > original.txt
````

### 2. Create a Hard Link

```bash
root@48b8c0cccba8:~# ln original.txt hardlink.txt
```

```bash
root@48b8c0cccba8:~# ls -li
total 8
33648841 -rw-r--r-- 2 root root 13 Jul 26 21:35 hardlink.txt
33648841 -rw-r--r-- 2 root root 13 Jul 26 21:35 original.txt
```

> `original.txt` and `hardlink.txt` will have the **same inode number** (`33648841`).
> This means they both point to the **same data on disk**.
> Editing or deleting one **doesn't affect** the other.

```bash
root@48b8c0cccba8:~# echo "updated!" >> hardlink.txt  
root@48b8c0cccba8:~# cat original.txt 
Hello World!
updated!
```

> You'll see the change in both — because they are the **same file** at the filesystem level.

### 3. Create a Symbolic Link

```bash
root@48b8c0cccba8:~# ln -s original.txt symlink.txt
```

```bash
root@48b8c0cccba8:~# ls -l 
total 8
-rw-r--r-- 2 root root 22 Jul 26 21:37 hardlink.txt
-rw-r--r-- 2 root root 22 Jul 26 21:37 original.txt
lrwxrwxrwx 1 root root 12 Jul 26 21:39 symlink.txt -> original.txt
```

> `symlink.txt` will show something like: `symlink.txt -> original.txt`.
> It's just a **shortcut**, not the actual file.

### 4. Delete the Original File

```bash
root@48b8c0cccba8:~# rm original.txt
root@48b8c0cccba8:~# ls -li 
total 4
33648841 -rw-r--r-- 1 root root 22 Jul 26 21:37 hardlink.txt
33648843 lrwxrwxrwx 1 root root 12 Jul 26 21:39 symlink.txt -> original.txt
```

```bash
root@48b8c0cccba8:~# cat symlink.txt 
cat: symlink.txt: No such file or directory
```

> Now:
>
> * `hardlink.txt` still works (the data is still accessible).
> * `symlink.txt` is **broken** — it points to a non-existent file.


### ✅ Summary

| Type          | Inode Shared?         | Survives if Original Deleted? | Can Link to Directory? |
| ------------- | --------------------- | ----------------------------- | ---------------------- |
| Hard Link     | ✅ Yes                 | ✅ Yes                         | ❌ Usually not allowed  |
| Symbolic Link | ❌ No (points to path) | ❌ No (becomes broken)         | ✅ Yes                  |
