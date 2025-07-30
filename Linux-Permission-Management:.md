This section walks you through how Linux permissions work in practice. You’ll explore how to manage file access with default masks (`umask`), permission modification (`chmod`), ownership control (`chown`), and special permission bits (`setuid`, `setgid`, `sticky`). These concepts are essential in security contexts, especially in shared environments and when managing access escalation.

We’ll use a privileged Docker container for experimentation.

## Launch a Docker Container

```bash
docker run -it --rm --privileged ubuntu bash
```

> Using `--privileged` gives full permissions so we can set and test permission bits effectively.

## 1. `umask`: Default Permission Mask

`umask` defines the default permission subtraction mask for new files/directories.

### Check Current Umask

```bash
umask
# Output: 0022
```

> This means: subtract 022 from the default permissions.

| File Type | Base Permission | Minus Umask `022` | Final Permission |
| --------- | --------------- | ----------------- | ---------------- |
| File      | 666             | 022               | 644              |
| Directory | 777             | 022               | 755              |

### Set a Custom Umask

```bash
umask 0077
touch private.txt
mkdir private_dir
```

> `0077` gives read-write access only to the file owner:
>
> * `private.txt`: `-rw-------`
> * `private_dir`: `drwx------`

## 2. `chmod`: Change Permissions

`chmod` modifies file and directory permissions.

### Create a File and View Permissions

```bash
touch script.sh
ls -l script.sh
```

> Output: `-rw-r--r--` (644)

### Make It Executable

```bash
chmod +x script.sh
ls -l script.sh
```

> Output: `-rwxr-xr-x` (755)

### Remove All Permissions

```bash
chmod 000 script.sh
ls -l script.sh
```

> Output: `----------`

### Octal Summary

| Octal | Binary | rwx Representation |
| ----- | ------ | ------------------ |
| 7     | 111    | rwx                |
| 6     | 110    | rw-                |
| 5     | 101    | r-x                |
| 4     | 100    | r--                |
| 0     | 000    | ---                |

## 3. `chown`: Change Ownership

`chown` changes the user and/or group of a file or directory.

### Change Owner to `nobody`

```bash
chown nobody script.sh
ls -l script.sh
```

> Ownership now shows: `nobody:nogroup`

### Change Group Only

```bash
chown :staff script.sh
```

### Recursively Change Ownership

```bash
chown -R nobody:nogroup /some/dir
```

## 4. Special Permissions: `setuid`, `setgid`, `sticky`

These are *permission modifiers* for advanced behavior.

### 4.1 `setuid`: Run As File Owner

Used with **binaries**, it allows execution with the owner's privilege.

#### Scenario: A Root-Owned Script That Touches a File

```bash
touch /usr/local/bin/root_touch
chmod +x /usr/local/bin/root_touch
echo -e '#!/bin/bash\ntouch /tmp/root_was_here' > /usr/local/bin/root_touch
chmod u+s /usr/local/bin/root_touch
```

> `chmod u+s` sets the **setuid** bit.

But — it won't work on scripts for security reasons. Let’s use a compiled binary:

```c
// save as touchme.c
#include <unistd.h>
int main() {
    return execl("/usr/bin/touch", "touch", "/tmp/setuid_test", NULL);
}
```

```bash
apt update && apt install -y gcc
gcc touchme.c -o /usr/local/bin/touchme
chown root:root /usr/local/bin/touchme
chmod u+s /usr/local/bin/touchme
```

Now run as a **non-root user**:

```bash
su - nobody -s /bin/bash
/usr/local/bin/touchme
ls -l /tmp/setuid_test
```
> Output: File created by a binary run with **root privileges**

### Setuid Process Flow:

1. Binary has setuid and is owned by `root`
2. Any user runs it
3. Kernel executes with **effective UID = file owner (root)**
4. After execution, process retains elevated privileges unless dropped

>  **Security risk** if not audited properly — avoid in scripts.

### 4.2 `setgid`: Inherit Group Ownership

For **directories**:

* Files created inside inherit directory's group.

#### Scenario:

```bash
mkdir /project
chown root:devs /project
chmod g+s /project
```

Now create a file:

```bash
touch /project/testfile
ls -l /project
```

> All new files will be owned by group `devs`.

For **binaries**:

* Executes with **group** privileges (like setuid for groups).

### 4.3 `Sticky Bit`: Protect Files in Shared Directories

Used on shared directories like `/tmp`. Only the **owner** can delete their own files.

```bash
mkdir /shared
chmod 1777 /shared
```

> `1` in front sets sticky bit.

Now test it:

```bash
touch /shared/file1
chown nobody:nogroup /shared/file1
```

Try deleting as another user:

```bash
su - otheruser -s /bin/bash
rm /shared/file1
```
> Fails unless `otheruser` is also the owner.

## Permissions & Ownership Summary

| **Category**                | **Description**                                                      | **Key Concepts / Tools**                                    | **Practical Examples / Commands**                                      |
| --------------------------- | -------------------------------------------------------------------- | ----------------------------------------------------------- | ---------------------------------------------------------------------- |
| **Umask Basics**            | Default permission mask that restricts file/directory creation modes | `umask`, permission subtraction, default permissions        | `umask`, `umask 0022`, `umask 0077`                                    |
| **File Permissions**        | Setting file access rights for owner, group, and others              | `chmod`, symbolic vs numeric modes, read/write/execute bits | `chmod 755 file`, `chmod +x script.sh`, `chmod u=rw,go= file.txt`      |
| **Special Permission Bits** | Modify file behavior via special permissions                         | `setuid`, `setgid`, sticky bit                              | `chmod u+s binary`, `chmod g+s shared_dir`, `chmod +t /tmp`            |
| **Ownership Management**    | Assign or change the owner and group of files                        | `chown`, ownership recursion                                | `chown user file`, `chown user:group file`, `chown -R user:group dir/` |