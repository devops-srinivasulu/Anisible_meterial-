# Ansible File Module – Complete Guide (Beginner to Advanced)

The **Ansible File Module (`ansible.builtin.file`)** is one of the most important modules in Ansible. As a DevOps Engineer, you will use it regularly to manage files, directories, permissions, ownership, symbolic links, and cleanup operations on Linux servers.

I'll explain it from the basics to advanced level with:

1. What is the file module?
2. Why do we use it?
3. All important parameters.
4. All six `state` values.
5. Linux commands vs Ansible commands.
6. Ad-hoc commands.
7. Playbook examples.
8. Real-time DevOps scenarios.
9. Interview questions.
10. Practice exercises.

---

# 1. What is the Ansible File Module?

The Ansible File Module is used to manage files and directories on remote servers.

Its official module name is:

`ansible.builtin.file`

It can perform operations similar to these Linux commands:

| Linux command | Ansible file module |
|---|---|
| `touch` | Create an empty file |
| `mkdir` | Create a directory |
| `chmod` | Change permissions |
| `chown` | Change ownership |
| `chgrp` | Change group ownership |
| `ln -s` | Create a symbolic link |
| `ln` | Create a hard link |
| `rm` | Delete a file |
| `rm -rf` | Delete a directory recursively |

**Important:** The file module manages file properties and existence. It does not copy or write file contents.

For copying content, use the `copy` module.

Official documentation: [Ansible File Module Documentation](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/file_module.html?utm_source=chatgpt.com)

## 2. Basic Syntax

### Ad-hoc command syntax

```bash
ansible all -i inventory.ini -m ansible.builtin.file -a "path=/tmp/test.txt state=touch"
```

### Playbook syntax

```yaml
---
- name: File Module Example
  hosts: all
  become: yes

  tasks:
    - name: Create a file
      ansible.builtin.file:
        path: /tmp/test.txt
        state: touch
```

Let's understand each parameter.

| Parameter | Meaning |
|---|---|
| `path` | Location of the file or directory |
| `state` | What action Ansible should perform |
| `owner` | Owner of the file |
| `group` | Group ownership |
| `mode` | File permissions |
| `recurse` | Apply properties recursively |
| `src` | Source path for links |
| `force` | Force link creation |
| `follow` | Follow symbolic links |
| `attributes` | Manage filesystem attributes |
| `access_time` | Set access time |
| `modification_time` | Set modification time |
| `seuser` | SELinux user |
| `setype` | SELinux type |

---

# 3. Understanding All Six State Values

This is the MOST IMPORTANT concept in the file module.

There are six important state values:

| State | Function |
|---|---|
| `touch` | Create an empty file |
| `directory` | Create a directory |
| `file` | Manage an existing file |
| `absent` | Delete a file or directory |
| `link` | Create a symbolic link |
| `hard` | Create a hard link |

Let's understand each one practically.

# 4. STATE = touch

### What is touch?

In Linux, the `touch` command creates an empty file.

Linux command:

```bash
touch /tmp/hello.txt
```

Equivalent Ansible command:

### A. Ad-hoc command

```bash
ansible all -i inventory.ini -m file -a "path=/tmp/hello.txt state=touch"
```

What happens?

- Connects to all servers.
- Checks whether `hello.txt` exists.
- If it doesn't exist, creates an empty file.
- If it already exists, updates its access and modification timestamps.

### B. Playbook

Create a file named `touch.yml`.

```yaml
---
- name: Create Empty File
  hosts: all
  become: yes

  tasks:
    - name: Create hello.txt
      ansible.builtin.file:
        path: /tmp/hello.txt
        state: touch
```

Execute:

```bash
ansible-playbook -i inventory.ini touch.yml
```

### C. Create a file with permissions

Ad-hoc:

```bash
ansible all -i inventory.ini -m file -a "path=/tmp/hello.txt state=touch mode=0644"
```

Playbook:

```yaml
---
- name: Create File With Permissions
  hosts: all
  become: yes

  tasks:
    - name: Create hello.txt
      ansible.builtin.file:
        path: /tmp/hello.txt
        state: touch
        mode: '0644'
```

**Remember:**

`touch` creates an empty file. It does not write content into the file.

---

# 5. STATE = directory

Used to create directories on remote servers.

Linux equivalent:

```bash
mkdir /opt/devops
```

### A. Ad-hoc commands

Create a directory:

```bash
ansible all -i inventory.ini -m file -a "path=/opt/devops state=directory"
```

Create a directory with permissions:

```bash
ansible all -i inventory.ini -m file -a "path=/opt/devops state=directory mode=0755"
```

Create a nested directory:

```bash
ansible all -i inventory.ini -m file -a "path=/opt/devops/ansible/projects state=directory mode=0755"
```

Ansible automatically creates the intermediate directories.

### B. Playbook

```yaml
---
- name: Create Directories
  hosts: all
  become: yes

  tasks:

    - name: Create DevOps directory
      ansible.builtin.file:
        path: /opt/devops
        state: directory
        mode: '0755'

    - name: Create Ansible directory
      ansible.builtin.file:
        path: /opt/devops/ansible
        state: directory
        mode: '0755'

    - name: Create Projects directory
      ansible.builtin.file:
        path: /opt/devops/ansible/projects
        state: directory
        mode: '0755'
```

### C. Create multiple directories using loops

Instead of writing multiple tasks, we can use a loop.

```yaml
---
- name: Create Multiple Directories
  hosts: all
  become: yes

  tasks:

    - name: Create directories
      ansible.builtin.file:
        path: "{{ item }}"
        state: directory
        mode: '0755'

      loop:
        - /opt/devops
        - /opt/jenkins
        - /opt/docker
        - /opt/ansible
        - /opt/kubernetes
```

This is commonly used in real-time DevOps automation.

---

# 6. STATE = file

This is where beginners often get confused.

**Important difference between `touch` and `file`:**

`state: file` does NOT create a new file.

It only manages an existing file.

For example:

Suppose `/tmp/hello.txt` already exists.

You want to change its permissions.

### A. Ad-hoc

```bash
ansible all -i inventory.ini -m file -a "path=/tmp/hello.txt state=file mode=0600"
```

### B. Change ownership

```bash
ansible all -i inventory.ini -m file -a "path=/tmp/hello.txt state=file owner=root"
```

### C. Change group

```bash
ansible all -i inventory.ini -m file -a "path=/tmp/hello.txt state=file group=root"
```

### D. Change permissions, owner and group together

```bash
ansible all -i inventory.ini -m file -a "path=/tmp/hello.txt state=file owner=root group=root mode=0644"
```

### E. Playbook

```yaml
---
- name: Manage Existing File
  hosts: all
  become: yes

  tasks:

    - name: Change file permissions and ownership
      ansible.builtin.file:
        path: /tmp/hello.txt
        state: file
        owner: root
        group: root
        mode: '0644'
```

### Important interview question

**What is the difference between `state: touch` and `state: file`?**

Answer:

`state: touch` creates an empty file if it does not exist and updates its timestamps if it already exists.

`state: file` manages an existing file's properties, such as ownership and permissions. It does not create a missing file.

---

# 7. Understanding Linux File Permissions (mode)

Before learning the remaining examples, you should understand Linux permissions.

Linux permissions have three categories:

| Category | Meaning |
|---|---|
| User (u) | File owner |
| Group (g) | Group members |
| Others (o) | Everyone else |

Three basic permissions:

| Permission | Value |
|---|---|
| Read (r) | 4 |
| Write (w) | 2 |
| Execute (x) | 1 |

### Example: 755

```bash
chmod 755 hello.sh
```

Breakdown:

| Category | Permission | Value |
|---|---|---|
| Owner | rwx | 7 |
| Group | r-x | 5 |
| Others | r-x | 5 |

Ansible:

```yaml
- name: Set permissions
  ansible.builtin.file:
    path: /tmp/hello.sh
    state: file
    mode: '0755'
```

### Common permission values

| Permission | Meaning | Common usage |
|---|---|---|
| `0777` | Full access to everyone | Generally avoid |
| `0755` | Owner full, others read/execute | Directories and executables |
| `0644` | Owner read/write, others read | Normal files |
| `0600` | Owner read/write only | Sensitive files |
| `0700` | Owner full access only | Private directories |
| `0400` | Owner read-only | Restricted files |
| `0444` | Everyone read-only | Public read-only files |

**Important DevOps practice:**

Always quote permission values:

```yaml
mode: '0644'
```

Avoid:

```yaml
mode: 0644
```

Quoting prevents YAML from interpreting the number incorrectly.

### Symbolic permissions

You can also use Linux-style symbolic permissions.

Ad-hoc:

```bash
ansible all -i inventory.ini -m file -a "path=/tmp/hello.txt state=file mode=u=rw,g=r,o=r"
```

Playbook:

```yaml
- name: Set symbolic permissions
  ansible.builtin.file:
    path: /tmp/hello.txt
    state: file
    mode: 'u=rw,g=r,o=r'
```

You can also add or remove permissions.

```yaml
mode: 'u+rw,g-w,o-rwx'
```

---

# 8. Understanding owner and group

Suppose you have a file:

```bash
/tmp/application.log
```

You want to assign ownership to the `ubuntu` user and `ubuntu` group.

Linux command:

```bash
chown ubuntu:ubuntu /tmp/application.log
```

### A. Ad-hoc

```bash
ansible all -i inventory.ini -m file -a "path=/tmp/application.log state=file owner=ubuntu group=ubuntu"
```

### B. Playbook

```yaml
---
- name: Change Ownership
  hosts: all
  become: yes

  tasks:

    - name: Change file owner and group
      ansible.builtin.file:
        path: /tmp/application.log
        state: file
        owner: ubuntu
        group: ubuntu
        mode: '0644'
```

**What is become: yes?**

It enables privilege escalation, generally using sudo.

You need it when managing files that require root permissions.

For example:

- `/etc/`
- `/var/www/`
- `/opt/`
- `/var/log/`

---

# 9. Understanding recurse

This is an important parameter for DevOps engineers.

`recurse: yes` means Ansible applies specified file attributes recursively to the contents of a directory.

For example:

Your directory structure:

```text
/opt/myapp/
       |
       |-- app.py
       |-- config/
       |      |-- database.yml
       |
       |-- logs/
              |-- application.log
```

You want to change the ownership of everything under `/opt/myapp` to `ubuntu`.

Linux equivalent:

```bash
chown -R ubuntu:ubuntu /opt/myapp
```

### A. Ad-hoc

```bash
ansible all -i inventory.ini -m file -a "path=/opt/myapp state=directory owner=ubuntu group=ubuntu recurse=yes"
```

### B. Playbook

```yaml
---
- name: Recursive Ownership Management
  hosts: all
  become: yes

  tasks:

    - name: Change ownership recursively
      ansible.builtin.file:
        path: /opt/myapp
        state: directory
        owner: ubuntu
        group: ubuntu
        recurse: yes
```

You can also recursively change permissions:

```yaml
- name: Change permissions recursively
  ansible.builtin.file:
    path: /opt/myapp
    state: directory
    mode: '0755'
    recurse: yes
```

**Important:** Be careful when using recursive permissions.

Files and directories often require different permissions.

For example:

- Directories: `0755`
- Files: `0644`

Applying `0755` recursively makes ordinary files executable too.

For more precise management, use `find` with separate tasks for files and directories.

---

# 10. STATE = absent

Used to delete files and directories.

Linux commands:

```bash
rm hello.txt
```

For directories:

```bash
rm -rf /opt/oldapp
```

### A. Ad-hoc

Delete a file:

```bash
ansible all -i inventory.ini -m file -a "path=/tmp/hello.txt state=absent"
```

Delete a directory:

```bash
ansible all -i inventory.ini -m file -a "path=/opt/oldapp state=absent"
```

Ansible automatically removes the directory and its contents recursively.

### B. Playbook

```yaml
---
- name: Delete Files and Directories
  hosts: all
  become: yes

  tasks:

    - name: Delete old file
      ansible.builtin.file:
        path: /tmp/hello.txt
        state: absent

    - name: Delete old application directory
      ansible.builtin.file:
        path: /opt/oldapp
        state: absent
```

### Important

`state: absent` is destructive.

If you specify:

```yaml
path: /var/www/html
state: absent
```

Ansible will delete the entire directory and its contents.

Always verify the path before executing deletion tasks on production servers.

---

# 11. STATE = link (Symbolic Link)

First, understand symbolic links.

A symbolic link is similar to a shortcut in Windows.

For example:

Actual application directory:

```text
/var/www/myapp/releases/v1
```

You want to create a shortcut:

```text
/var/www/myapp/current
```

The `current` path points to `releases/v1`.

Linux command:

```bash
ln -s /var/www/myapp/releases/v1 /var/www/myapp/current
```

### A. Ad-hoc

```bash
ansible all -i inventory.ini -m file -a "src=/var/www/myapp/releases/v1 path=/var/www/myapp/current state=link"
```

### B. Playbook

```yaml
---
- name: Create Symbolic Link
  hosts: all
  become: yes

  tasks:

    - name: Create current application symlink
      ansible.builtin.file:
        src: /var/www/myapp/releases/v1
        path: /var/www/myapp/current
        state: link
```

### C. Verify

On the remote server:

```bash
ls -l /var/www/myapp/
```

Expected output:

```text
current -> /var/www/myapp/releases/v1
```

### D. Using force

Suppose the destination already exists as a normal file.

You want to replace it with a symbolic link.

```yaml
- name: Force symbolic link creation
  ansible.builtin.file:
    src: /opt/app
    path: /opt/current
    state: link
    force: yes
```

**Warning:** `force: yes` can replace an existing destination file. Verify what is currently at that path before using it.

---

# 12. STATE = hard (Hard Link)

A hard link is another name for the same underlying filesystem object.

Unlike a symbolic link, a hard link points to the same inode as the original file.

Example:

Original file:

```text
/tmp/original.txt
```

Hard link:

```text
/tmp/backup.txt
```

Both names refer to the same inode.

### A. Linux command

```bash
ln /tmp/original.txt /tmp/backup.txt
```

### B. Ad-hoc

```bash
ansible all -i inventory.ini -m file -a "src=/tmp/original.txt path=/tmp/backup.txt state=hard"
```

### C. Playbook

```yaml
---
- name: Create Hard Link
  hosts: all
  become: yes

  tasks:

    - name: Create hard link
      ansible.builtin.file:
        src: /tmp/original.txt
        path: /tmp/backup.txt
        state: hard
```

### Symbolic link vs Hard link

| Feature | Symbolic Link | Hard Link |
|---|---|---|
| State | `link` | `hard` |
| Inode | Different | Same |
| Can point to directories | Yes | Generally no |
| Can cross filesystems | Yes | No |
| Can point to missing source | Yes | No |
| Linux command | `ln -s` | `ln` |

In real-world DevOps, symbolic links are commonly used for application releases and deployment directories.

---

# 13. Understanding force and follow

These two parameters are particularly useful when working with symbolic links.

### force

Controls whether Ansible should force creation of a symbolic or hard link in certain situations.

Example:

```yaml
- name: Create symlink forcefully
  ansible.builtin.file:
    src: /opt/application
    path: /opt/current
    state: link
    force: yes
```

### follow

Controls whether Ansible follows an existing symbolic link when managing the target's properties.

Example:

```yaml
- name: Change permissions through symlink
  ansible.builtin.file:
    path: /opt/current
    state: file
    mode: '0755'
    follow: yes
```

The default for `follow` is `yes` in current Ansible documentation.

---

# 14. Understanding attributes

The `attributes` parameter manages filesystem attributes using Linux `chattr` functionality.

For example:

Linux command:

```bash
chattr +i /tmp/important.txt
```

This makes the file immutable.

Even root cannot normally modify or delete the file until the immutable attribute is removed.

### A. Ad-hoc

```bash
ansible all -i inventory.ini -m file -a "path=/tmp/important.txt state=file attributes=+i"
```

Remove immutable attribute:

```bash
ansible all -i inventory.ini -m file -a "path=/tmp/important.txt state=file attributes=-i"
```

### B. Playbook

```yaml
---
- name: Manage File Attributes
  hosts: all
  become: yes

  tasks:

    - name: Make file immutable
      ansible.builtin.file:
        path: /tmp/important.txt
        state: file
        attributes: '+i'
```

Remove immutable attribute:

```yaml
- name: Remove immutable attribute
  ansible.builtin.file:
    path: /tmp/important.txt
    state: file
    attributes: '-i'
```

Other Linux attributes depend on filesystem support.

---

# 15. Understanding access_time and modification_time

Linux files have timestamps.

Two important timestamps:

**Access time (atime):** When the file was last accessed.

**Modification time (mtime):** When the file content was last modified.

Ansible can manage these timestamps.

### Example: Update timestamps

Ad-hoc:

```bash
ansible all -i inventory.ini -m file -a "path=/tmp/hello.txt state=file access_time=now modification_time=now"
```

Playbook:

```yaml
---
- name: Manage File Timestamps
  hosts: all
  become: yes

  tasks:

    - name: Update access and modification time
      ansible.builtin.file:
        path: /tmp/hello.txt
        state: file
        access_time: now
        modification_time: now
```

You can also preserve existing timestamps:

```yaml
- name: Preserve timestamps
  ansible.builtin.file:
    path: /tmp/hello.txt
    state: file
    access_time: preserve
    modification_time: preserve
```

---

# 16. Understanding SELinux parameters

In RHEL, CentOS, Rocky Linux and Amazon Linux environments, SELinux may be enabled.

SELinux controls access to files using security contexts.

The file module supports:

| Parameter | Purpose |
|---|---|
| `seuser` | SELinux user |
| `serole` | SELinux role |
| `setype` | SELinux type |
| `selevel` | SELinux security level |

Example:

```yaml
---
- name: Configure SELinux Context
  hosts: all
  become: yes

  tasks:

    - name: Configure website directory
      ansible.builtin.file:
        path: /var/www/html
        state: directory
        owner: apache
        group: apache
        mode: '0755'
        setype: httpd_sys_content_t
```

This example is relevant to Apache web servers on SELinux-enabled systems.

Note: The SELinux type must be appropriate for the actual application and policy.

---

# 17. Complete Real-Time DevOps Project

Now let's combine everything into one practical scenario.

### Scenario

You are a DevOps Engineer.

Your manager asks you to prepare the application directory structure on three EC2 instances.

Requirements:

1. Create `/opt/vensai`.
2. Create application, logs and backup directories.
3. Create an empty application log file.
4. Set owner to `ubuntu`.
5. Set group to `ubuntu`.
6. Set directory permissions to `0755`.
7. Set log file permissions to `0644`.
8. Create a symbolic link.
9. Delete an old temporary directory.

Let's implement it.

### Inventory file

`inventory.ini`

```ini
[webservers]
172.31.30.27
172.31.30.28
172.31.30.29

[webservers:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=devops.pem
```

### Playbook

Create `file-module-project.yml`.

```yaml
---
- name: Complete File Module Project
  hosts: webservers
  become: yes

  tasks:

    - name: Create main application directory
      ansible.builtin.file:
        path: /opt/vensai
        state: directory
        owner: ubuntu
        group: ubuntu
        mode: '0755'

    - name: Create application directory
      ansible.builtin.file:
        path: /opt/vensai/app
        state: directory
        owner: ubuntu
        group: ubuntu
        mode: '0755'

    - name: Create logs directory
      ansible.builtin.file:
        path: /opt/vensai/logs
        state: directory
        owner: ubuntu
        group: ubuntu
        mode: '0755'

    - name: Create backup directory
      ansible.builtin.file:
        path: /opt/vensai/backup
        state: directory
        owner: ubuntu
        group: ubuntu
        mode: '0755'

    - name: Create application log file
      ansible.builtin.file:
        path: /opt/vensai/logs/application.log
        state: touch
        owner: ubuntu
        group: ubuntu
        mode: '0644'

    - name: Create symbolic link
      ansible.builtin.file:
        src: /opt/vensai/app
        path: /opt/vensai/current
        state: link
        owner: ubuntu
        group: ubuntu

    - name: Delete old temporary directory
      ansible.builtin.file:
        path: /tmp/old-vensai
        state: absent
```

### Execute

```bash
ansible-playbook -i inventory.ini file-module-project.yml
```

### Verify on remote servers

```bash
ls -l /opt/vensai/
```

```bash
ls -lR /opt/vensai/
```

Check permissions:

```bash
stat /opt/vensai/logs/application.log
```

Check symbolic link:

```bash
readlink /opt/vensai/current
```

---

# 18. Idempotency in File Module

This is one of the most important Ansible concepts.

**What is idempotency?**

Idempotency means running the same Ansible task multiple times should produce the same desired final state without unnecessary changes.

Example:

```yaml
- name: Create directory
  ansible.builtin.file:
    path: /opt/devops
    state: directory
    mode: '0755'
```

First execution:

```text
changed=1
```

Second execution:

```text
changed=0
```

Why?

Because the directory already exists with the correct permissions.

Ansible checks the current state and only makes changes when necessary.

**Exception:** `state: touch` updates timestamps and therefore normally reports a change on every execution.

---

# 19. Ad-hoc Commands Cheat Sheet

These are important commands to practice.

Assume your inventory is `inventory.ini`.

| Operation | Command |
|---|---|
| Create empty file | `ansible all -i inventory.ini -m file -a "path=/tmp/test.txt state=touch"` |
| Create directory | `ansible all -i inventory.ini -m file -a "path=/opt/devops state=directory"` |
| Create directory with permissions | `ansible all -i inventory.ini -m file -a "path=/opt/devops state=directory mode=0755"` |
| Change permissions | `ansible all -i inventory.ini -m file -a "path=/tmp/test.txt state=file mode=0644"` |
| Change owner | `ansible all -i inventory.ini -m file -a "path=/tmp/test.txt state=file owner=ubuntu"` |
| Change group | `ansible all -i inventory.ini -m file -a "path=/tmp/test.txt state=file group=ubuntu"` |
| Change owner and group | `ansible all -i inventory.ini -m file -a "path=/tmp/test.txt state=file owner=ubuntu group=ubuntu"` |
| Recursive ownership | `ansible all -i inventory.ini -m file -a "path=/opt/devops state=directory owner=ubuntu group=ubuntu recurse=yes"` |
| Delete file | `ansible all -i inventory.ini -m file -a "path=/tmp/test.txt state=absent"` |
| Delete directory | `ansible all -i inventory.ini -m file -a "path=/opt/old state=absent"` |
| Create symbolic link | `ansible all -i inventory.ini -m file -a "src=/opt/app path=/opt/current state=link"` |
| Create hard link | `ansible all -i inventory.ini -m file -a "src=/tmp/original.txt path=/tmp/backup.txt state=hard"` |
| Make immutable | `ansible all -i inventory.ini -m file -a "path=/tmp/test.txt state=file attributes=+i"` |

Remember to use `-b` or `--become` when the remote operation requires sudo.

Example:

```bash
ansible all -i inventory.ini -b -m file -a "path=/opt/devops state=directory owner=root group=root mode=0755"
```

---

# 20. File Module vs Copy Module vs Template Module

This is another important interview topic.

| Feature | File | Copy | Template |
|---|---|---|---|
| Create directories | Yes | Parent directories can be created | Parent directories can be created |
| Create empty files | Yes | Yes | Yes |
| Write file content | No | Yes | Yes |
| Change permissions | Yes | Yes | Yes |
| Change ownership | Yes | Yes | Yes |
| Dynamic variables | No | Limited content substitution | Yes, Jinja2 |
| Delete files | Yes | No | No |
| Create symbolic links | Yes | Yes | Yes |

### Example: File module

```yaml
- name: Create directory
  ansible.builtin.file:
    path: /opt/myapp
    state: directory
```

### Example: Copy module

```yaml
- name: Copy application configuration
  ansible.builtin.copy:
    src: application.conf
    dest: /opt/myapp/application.conf
    mode: '0644'
```

### Example: Template module

```yaml
- name: Deploy dynamic configuration
  ansible.builtin.template:
    src: application.conf.j2
    dest: /opt/myapp/application.conf
    mode: '0644'
```

**Remember:**

- File = Manage file properties.
- Copy = Copy file contents.
- Template = Generate dynamic files using variables.

---

# 21. Important Interview Questions and Answers

### Q1. What is the Ansible file module?

The Ansible file module manages files, directories, permissions, ownership, symbolic links, hard links and file attributes on remote hosts.

### Q2. What are the six states in the file module?

`touch`, `directory`, `file`, `absent`, `link`, and `hard`.

### Q3. Does state=file create a new file?

No. It only manages an existing file. To create an empty file, use `state: touch`.

### Q4. How do you create a directory?

```yaml
- ansible.builtin.file:
    path: /opt/devops
    state: directory
```

### Q5. How do you delete a directory recursively?

```yaml
- ansible.builtin.file:
    path: /opt/old
    state: absent
```

### Q6. What is recurse?

It applies specified attributes, such as ownership and permissions, recursively to the contents of a directory.

### Q7. What is the difference between link and hard?

`link` creates a symbolic link, whereas `hard` creates a hard link referring to the same inode as the source.

### Q8. What is the purpose of mode?

It controls file permissions, such as read, write and execute permissions.

### Q9. Why do we use become: yes?

It enables privilege escalation, generally through sudo, to perform administrative operations on remote servers.

### Q10. What is idempotency?

It ensures repeated executions maintain the desired state without making unnecessary changes.

### Q11. Can the file module write content?

No. Use the copy or template module to write content.

### Q12. What is the purpose of force?

It allows Ansible to force link creation in certain situations, such as replacing an existing destination file with a symbolic link.

### Q13. What happens if you use state=directory on an existing directory?

Ansible ensures the directory exists and applies the requested properties.

### Q14. Can we create multiple directories using one task?

Yes. Use loops.

### Q15. What happens if the file doesn't exist and you use state=absent?

Ansible does not fail. It ensures the path is absent.

---

# 22. Practice Exercises (Try Yourself)

Now I want you to practise like a real DevOps Engineer.

Use your existing Ansible controller and EC2 managed nodes.

**Level 1 – Beginner**

1. Create `/opt/devops`.
2. Create an empty file `/opt/devops/hello.txt`.
3. Set permissions to `0644`.
4. Change owner to `ubuntu`.
5. Change group to `ubuntu`.

**Level 2 – Intermediate**

6. Create the following directories:

```text
/opt/project/
       |
       |-- frontend/
       |-- backend/
       |-- database/
       |-- logs/
       |-- backup/
```

7. Change ownership of `/opt/project` recursively.
8. Create a symbolic link named `/opt/current` pointing to `/opt/project`.
9. Create a hard link for an existing file.
10. Delete `/opt/project/backup`.

**Level 3 – Advanced**

11. Create a directory `/var/www/myapp`.
12. Set ownership to `www-data`.
13. Set directory permissions to `0755`.
14. Create an empty `application.log`.
15. Set log permissions to `0640`.
16. Create a symbolic link named `/var/www/current`.
17. Make an existing important file immutable.
18. Remove the immutable attribute.

Try completing these using both ad-hoc commands and playbooks.

---

## 23. Most Important Commands to Remember

If you remember only these six commands, you can handle most basic file module operations:

```bash
# 1. Create empty file
ansible all -m file -a "path=/tmp/test.txt state=touch"

# 2. Create directory
ansible all -m file -a "path=/opt/devops state=directory"

# 3. Change permissions
ansible all -m file -a "path=/tmp/test.txt state=file mode=0644"

# 4. Change ownership
ansible all -m file -a "path=/tmp/test.txt state=file owner=ubuntu group=ubuntu"

# 5. Create symbolic link
ansible all -m file -a "src=/opt/app path=/opt/current state=link"

# 6. Delete file
ansible all -m file -a "path=/tmp/test.txt state=absent"
```

### Official learning resources

- [Ansible File Module – Official Documentation](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/file_module.html?utm_source=chatgpt.com)
- [Ansible Copy Module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/copy_module.html?utm_source=chatgpt.com)
- [Ansible Template Module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/template_module.html?utm_source=chatgpt.com)
- [Ansible Stat Module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/stat_module.html?utm_source=chatgpt.com)

**My recommendation:** Don't just memorize these commands. Practise all six states on your EC2 instances using both ad-hoc commands and playbooks. Once you're comfortable with the file module, learn the `copy`, `template`, and `stat` modules. Together, these four modules are extremely useful for real-world server configuration and deployment automation.
