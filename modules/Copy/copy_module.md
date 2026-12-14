# Ansible Copy Module – Complete Guide (Beginner to Advanced)

The Ansible **Copy module** is used to copy files from the Ansible Controller to remote managed servers.

In simple words:

Suppose you have:
- One Ansible Controller (Ubuntu).
- Three EC2 instances (managed nodes).
- An HTML file on your Ansible Controller.

You want to copy that HTML file to all three EC2 instances.

Instead of manually using `scp`, you can use Ansible's Copy module.

**Module name:** `ansible.builtin.copy`

Official documentation: [Ansible Copy Module Documentation](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/copy_module.html?utm_source=chatgpt.com)

---

# 1. Understanding the Copy Module

First, understand how the Copy module works.

Imagine your Ansible project has this structure:

```text
ansible-project/
│
├── inventory.ini
├── copy.yml
│
└── files/
    └── index.html
```

Your `index.html` file is present on the Ansible Controller.

You want to copy it to the remote EC2 instance:

```text
Remote EC2 Instance
       |
       └── /var/www/html/index.html
```

The Copy module transfers the file from the controller to the managed node.

### File transfer flow

```text
          Ansible Controller
          (Ubuntu Server)
                 |
                 |
           index.html
                 |
                 |
          Ansible Copy Module
                 |
                 | SSH Connection
                 |
        ---------------------
        |         |         |
       EC2-1    EC2-2     EC2-3
        |         |         |
        v         v         v
   /var/www/  /var/www/  /var/www/
     html       html       html
        |         |         |
   index.html index.html index.html
```

**Important:** By default, the `copy` module copies files from the controller to the managed nodes, not the other way around.

For copying files from remote servers to the controller, use `fetch`.

---

# 2. Basic Syntax

```yaml
---
- name: Copy file to remote server
  hosts: all
  become: yes

  tasks:
    - name: Copy HTML file
      ansible.builtin.copy:
        src: /home/ubuntu/index.html
        dest: /var/www/html/index.html
```

### Explanation

| Parameter | Explanation |
|---|---|
| `src` | Source file on the controller |
| `dest` | Destination path on the managed node |
| `content` | Directly provide content instead of a source file |
| `owner` | File owner |
| `group` | File group |
| `mode` | File permissions |
| `backup` | Create a backup before replacing an existing file |
| `force` | Control whether an existing destination is overwritten |
| `remote_src` | Copy from another location on the managed node |
| `directory_mode` | Permissions for newly created directories |
| `validate` | Validate a temporary file before installing it |
| `checksum` | Specify the expected checksum of the source file |
| `follow` | Follow destination symlinks when copying |

Let's understand each parameter with practical examples.

---

# 3. Ad-hoc Commands

Ad-hoc commands allow you to execute a single Ansible task without creating a playbook.

### Example 1: Copy a file to remote servers

Suppose you have a file:

```bash
/home/ubuntu/index.html
```

Copy it to all remote servers:

```bash
ansible all -i inventory.ini -b -m ansible.builtin.copy -a "src=/home/ubuntu/index.html dest=/tmp/index.html"
```

Explanation:

- `all` – Execute against all inventory hosts.
- `-i inventory.ini` – Inventory file.
- `-b` – Become root.
- `-m` – Specify the module.
- `src` – Source file on the controller.
- `dest` – Destination on the remote server.

### Example 2: Copy a file to a specific directory

```bash
ansible all -i inventory.ini -b -m copy -a "src=/home/ubuntu/test.txt dest=/opt/test.txt"
```

### Example 3: Change file permissions while copying

```bash
ansible all -i inventory.ini -b -m copy -a "src=/home/ubuntu/test.sh dest=/opt/test.sh mode=0755"
```

### Example 4: Copy a file with ownership

```bash
ansible all -i inventory.ini -b -m copy -a "src=/home/ubuntu/test.txt dest=/opt/test.txt owner=ubuntu group=ubuntu mode=0644"
```

---

# 4. Playbook Examples

## Example 1: Copy a file

Create a project:

```bash
mkdir ansible-copy
cd ansible-copy
mkdir files
```

Create a file:

```bash
vi files/index.html
```

Add:

```html
<html>
<head>
    <title>My Ansible Website</title>
</head>
<body>
    <h1>Hello from Ansible!</h1>
    <p>Successfully deployed using Ansible Copy Module.</p>
</body>
</html>
```

Now create a playbook:

```bash
vi copy.yml
```

Add:

```yaml
---
- name: Copy file to remote server
  hosts: all
  become: yes

  tasks:

    - name: Copy HTML file
      ansible.builtin.copy:
        src: files/index.html
        dest: /tmp/index.html
        mode: '0644'
```

Execute:

```bash
ansible-playbook -i inventory.ini copy.yml
```

Verify on the remote server:

```bash
cat /tmp/index.html
```

You should see the HTML content.

### What happens internally?

1. Ansible checks whether the source file exists on the controller.
2. It connects to the remote EC2 instance.
3. It checks the destination.
4. It transfers the file if required.
5. It applies the requested permissions.

---

# 5. Copy a File to Multiple EC2 Instances

Suppose your inventory contains:

```ini
[webservers]
172.31.30.27
172.31.30.28
172.31.30.29

[webservers:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=ansible-key.pem
```

Playbook:

```yaml
---
- name: Deploy website to multiple servers
  hosts: webservers
  become: yes

  tasks:

    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: yes

    - name: Copy website
      ansible.builtin.copy:
        src: files/index.html
        dest: /var/www/html/index.html
        owner: www-data
        group: www-data
        mode: '0644'

    - name: Start Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: yes
```

Execute:

```bash
ansible-playbook -i inventory.ini deploy-website.yml
```

Now the same website will be deployed to all three EC2 instances.

---

# 6. Understanding the Content Parameter

This is one of the most useful Copy module features.

You do not always need to create a source file.

You can directly provide content inside the playbook using `content`.

Example:

```yaml
---
- name: Create file using content
  hosts: all
  become: yes

  tasks:

    - name: Create a text file
      ansible.builtin.copy:
        content: |
          Hello from Ansible.

          This file was created using the Copy module.

          Learning DevOps Automation.
        dest: /opt/message.txt
        mode: '0644'
```

Execute:

```bash
ansible-playbook -i inventory.ini content.yml
```

Verify:

```bash
cat /opt/message.txt
```

Output:

```text
Hello from Ansible.

This file was created using the Copy module.

Learning DevOps Automation.
```

### Difference between `src` and `content`

| Parameter | Purpose |
|---|---|
| `src` | Copy an existing file |
| `content` | Create a file with specified text |

**Real-world usage:**

You can use `content` to create:
- Environment configuration files.
- Application configuration files.
- Small scripts.
- Text files.
- Simple systemd service definitions.

For complex dynamic configuration files, the Template module is generally better.

---

# 7. Understanding File Permissions – Mode

Linux file permissions are very important when deploying applications.

Example:

```yaml
- name: Copy application file
  ansible.builtin.copy:
    src: files/app.sh
    dest: /opt/app.sh
    mode: '0755'
```

### Common permissions

| Mode | Meaning | Usage |
|---|---|---|
| `0644` | Owner can read/write; others can read | HTML, text, configuration files |
| `0755` | Owner can read/write/execute; others can read/execute | Executable scripts and directories |
| `0600` | Only owner can read/write | Sensitive files |
| `0700` | Only owner can read/write/execute | Private scripts/directories |
| `0640` | Owner read/write; group read | Restricted configuration files |

### Example: Copy a shell script

On the controller:

```bash
vi backup.sh
```

Add:

```bash
#!/bin/bash

echo "Starting backup"
date
echo "Backup completed"
```

Playbook:

```yaml
---
- name: Deploy shell script
  hosts: all
  become: yes

  tasks:

    - name: Copy backup script
      ansible.builtin.copy:
        src: backup.sh
        dest: /opt/backup.sh
        owner: root
        group: root
        mode: '0755'

    - name: Execute backup script
      ansible.builtin.command:
        cmd: /opt/backup.sh
```

Now the script is copied and executed on the remote server.

---

# 8. Owner and Group Parameters

Suppose you want to copy a file and assign it to the Nginx user.

On Ubuntu, Nginx generally runs as `www-data`.

Example:

```yaml
---
- name: Copy file with ownership
  hosts: all
  become: yes

  tasks:

    - name: Copy website file
      ansible.builtin.copy:
        src: index.html
        dest: /var/www/html/index.html
        owner: www-data
        group: www-data
        mode: '0644'
```

Verify:

```bash
ls -l /var/www/html/index.html
```

Example output:

```text
-rw-r--r-- 1 www-data www-data 150 index.html
```

---

# 9. Backup Parameter

Suppose you already have an Nginx configuration file:

```text
/etc/nginx/nginx.conf
```

You want to replace it with a new configuration, but you also want to keep a backup of the old file.

Use `backup: yes`.

```yaml
---
- name: Copy configuration with backup
  hosts: all
  become: yes

  tasks:

    - name: Update Nginx configuration
      ansible.builtin.copy:
        src: nginx.conf
        dest: /etc/nginx/nginx.conf
        backup: yes
        owner: root
        group: root
        mode: '0644'
```

Before replacing the file, Ansible creates a backup of the previous destination file.

You can inspect:

```bash
ls -l /etc/nginx/
```

You will find a backup file with a timestamp in its name.

**When is this useful?**

- Production configuration changes.
- Nginx configuration updates.
- Application configuration changes.
- Important system configuration files.

---

# 10. Understanding remote_src

By default:

```yaml
remote_src: no
```

This means the source file is located on the Ansible Controller.

But what if the file already exists on the remote server and you want to copy it to another directory on that same server?

Use:

```yaml
remote_src: yes
```

### Example

Suppose a file already exists on the remote server:

```text
/tmp/application.conf
```

You want to copy it to:

```text
/etc/myapp/application.conf
```

Playbook:

```yaml
---
- name: Copy file within remote server
  hosts: all
  become: yes

  tasks:

    - name: Copy existing remote file
      ansible.builtin.copy:
        src: /tmp/application.conf
        dest: /etc/myapp/application.conf
        remote_src: yes
```

### Difference

| Setting | Source location |
|---|---|
| `remote_src: no` | Ansible Controller |
| `remote_src: yes` | Remote managed server |

This is an important interview question.

---

# 11. Force Parameter

The `force` parameter controls whether an existing destination file is overwritten.

### Example 1: Force yes

```yaml
- name: Copy and overwrite file
  ansible.builtin.copy:
    src: index.html
    dest: /var/www/html/index.html
    force: yes
```

If the destination file is different, Ansible replaces it with the source file.

### Example 2: Force no

```yaml
- name: Copy only if destination does not exist
  ansible.builtin.copy:
    src: index.html
    dest: /var/www/html/index.html
    force: no
```

If the destination already exists, Ansible does not overwrite it.

**Important:** The default value is `force: yes`. Ansible still checks whether a change is necessary, so it does not blindly overwrite an identical file every time.

---

# 12. Validate Parameter – Advanced and Important

Imagine you are updating an Nginx configuration.

You don't want to replace a working configuration with an invalid one.

The Copy module supports `validate`.

Example:

```yaml
---
- name: Update Nginx configuration safely
  hosts: all
  become: yes

  tasks:

    - name: Copy Nginx configuration
      ansible.builtin.copy:
        src: files/nginx.conf
        dest: /etc/nginx/nginx.conf
        backup: yes
        validate: 'nginx -t -c %s'
```

### How does it work?

1. Ansible creates a temporary file with the new content.
2. It runs the validation command against that temporary file.
3. If validation succeeds, Ansible replaces the destination file.
4. If validation fails, the existing destination file remains unchanged.

Here, `%s` represents the temporary file path.

**Important:** This example assumes the supplied configuration can be validated independently. Nginx configurations that include other files may require additional consideration when validating a temporary file.

---

# 13. Copy an Entire Directory

Suppose your controller contains:

```text
website/
│
├── index.html
├── about.html
├── contact.html
│
└── css/
    └── style.css
```

You want to copy the website directory to the remote server.

### Example 1: Copy directory contents

```yaml
---
- name: Copy website directory
  hosts: all
  become: yes

  tasks:

    - name: Copy website files
      ansible.builtin.copy:
        src: website/
        dest: /var/www/html/
        mode: '0644'
```

When the source path ends with `/`, Ansible copies the contents of the source directory into the destination.

### Example 2: Copy directory itself

```yaml
- name: Copy website directory
  ansible.builtin.copy:
    src: website
    dest: /var/www/html/
```

Without the trailing slash, the source directory itself is copied into the destination.

The resulting directory structure differs.

**Note:** For large directories or repeated synchronization, consider using `ansible.posix.synchronize`, which uses rsync.

---

# 14. Copy Module vs Fetch Module

This is another important interview question.

| Feature | Copy | Fetch |
|---|---|---|
| Direction | Controller → Remote | Remote → Controller |
| Purpose | Deploy files | Collect files |
| Common usage | Deploy application/configuration | Collect logs/backups |
| Module | `ansible.builtin.copy` | `ansible.builtin.fetch` |

### Copy example

```yaml
- name: Copy file to EC2
  ansible.builtin.copy:
    src: app.conf
    dest: /etc/myapp/app.conf
```

### Fetch example

Suppose you want to collect Nginx logs from remote EC2 instances.

```yaml
---
- name: Fetch Nginx logs
  hosts: all
  become: yes

  tasks:

    - name: Collect access logs
      ansible.builtin.fetch:
        src: /var/log/nginx/access.log
        dest: ./logs/
        flat: yes
```

Now the logs are downloaded to your Ansible Controller.

---

# 15. Real-World DevOps Example – Deploy a Spring Boot Application

Let's consider a practical deployment.

You have:
- Ansible Controller.
- Ubuntu EC2 instance.
- Spring Boot JAR file.
- Java 21 installed on the remote server.

Your project structure:

```text
springboot-deployment/
│
├── inventory.ini
├── deploy.yml
│
└── files/
    └── employee-service.jar
```

Complete playbook:

```yaml
---
- name: Deploy Spring Boot application
  hosts: all
  become: yes

  tasks:

    - name: Create application directory
      ansible.builtin.file:
        path: /opt/employee-service
        state: directory
        owner: ubuntu
        group: ubuntu
        mode: '0755'

    - name: Copy Spring Boot JAR
      ansible.builtin.copy:
        src: files/employee-service.jar
        dest: /opt/employee-service/employee-service.jar
        owner: ubuntu
        group: ubuntu
        mode: '0644'
        backup: yes

    - name: Create systemd service file
      ansible.builtin.copy:
        dest: /etc/systemd/system/employee-service.service
        content: |
          [Unit]
          Description=Employee Spring Boot Application
          After=network.target

          [Service]
          User=ubuntu
          WorkingDirectory=/opt/employee-service
          ExecStart=/usr/bin/java -jar /opt/employee-service/employee-service.jar
          Restart=always

          [Install]
          WantedBy=multi-user.target
      notify: Restart Employee Service

    - name: Enable and start service
      ansible.builtin.systemd_service:
        name: employee-service
        enabled: yes
        state: started
        daemon_reload: yes

  handlers:

    - name: Restart Employee Service
      ansible.builtin.systemd_service:
        name: employee-service
        state: restarted
        daemon_reload: yes
```

Execute:

```bash
ansible-playbook -i inventory.ini deploy.yml
```

**What did we achieve?**

1. Created an application directory.
2. Copied the JAR file from the controller.
3. Created a systemd service file.
4. Reloaded systemd configuration.
5. Enabled the application at boot.
6. Started the application.

This is a basic example of how Copy, File and Systemd modules work together in DevOps automation.

For a production deployment, you should also configure application secrets securely, use a dedicated service account, and add a health check.

---

# 16. Important Copy Module Parameters – Quick Reference

| Parameter | Purpose |
|---|---|
| `src` | Source file |
| `dest` | Destination file or directory |
| `content` | Create file using provided content |
| `owner` | Set file owner |
| `group` | Set file group |
| `mode` | Set permissions |
| `backup` | Backup existing destination before replacing |
| `force` | Control overwriting |
| `remote_src` | Copy from the managed host |
| `directory_mode` | Set permissions on newly created directories |
| `validate` | Validate temporary file before installation |
| `checksum` | Verify source file checksum |
| `follow` | Follow destination symlinks |
| `decrypt` | Automatically decrypt vaulted source files when applicable |

---

# 17. Common Errors and Solutions

### Error 1: Source file not found

```text
Could not find or access /home/ubuntu/index.html
```

Solution:

Check the file on the Ansible Controller:

```bash
ls -l /home/ubuntu/index.html
```

Remember: `src` normally refers to the controller's filesystem.

### Error 2: Permission denied

```text
Permission denied
```

Solution:

Use:

```yaml
become: yes
```

This allows Ansible to perform privileged operations on the remote server.

### Error 3: Incorrect file permissions

Check:

```bash
ls -l /var/www/html/index.html
```

Set the required permissions:

```yaml
mode: '0644'
```

### Error 4: Destination directory does not exist

You can create it first using the File module:

```yaml
- name: Create destination directory
  ansible.builtin.file:
    path: /opt/myapp
    state: directory
    mode: '0755'
```

Then copy your file.

---

# 18. Interview Questions and Answers

**Q1. What is the Ansible Copy module?**

The Copy module is used to transfer files from the Ansible Controller to remote managed nodes. It can also create files using inline content and manage ownership and permissions.

**Q2. What is the difference between `src` and `dest`?**

- `src`: Source location of the file, normally on the Ansible Controller.
- `dest`: Destination location on the remote managed node.

**Q3. What is `remote_src`?**

It specifies whether the source file is located on the remote managed host rather than the controller.

**Q4. What is the difference between Copy and Fetch?**

Copy transfers files from the controller to managed nodes, whereas Fetch transfers files from managed nodes to the controller.

**Q5. What is the purpose of `backup: yes`?**

It creates a backup of the existing destination file before replacing it.

**Q6. What is the purpose of `content`?**

It allows you to create a file directly from text provided in the playbook without requiring a separate source file.

**Q7. What is the purpose of `mode`?**

It defines Linux file permissions, such as `0644`, `0755`, and `0600`.

**Q8. Is the Copy module idempotent?**

Yes. If the destination file already contains the same content and has the required attributes, Ansible generally reports no change.

**Q9. What is the difference between Copy and Template?**

- Copy transfers static files.
- Template dynamically generates files using Jinja2 variables and expressions.

---

# 19. Practical Tasks – Try Yourself

Use your existing Ansible Controller and EC2 inventory.

| Level | Task |
|---|---|
| Beginner | Copy `test.txt` from the controller to EC2. |
| Beginner | Create a file using the `content` parameter. |
| Beginner | Copy a file with `0644` permissions. |
| Beginner | Copy a shell script with `0755` permissions. |
| Intermediate | Copy a file and change its owner to `ubuntu`. |
| Intermediate | Copy a file with `backup: yes`. |
| Intermediate | Copy a directory containing HTML and CSS files. |
| Intermediate | Use `remote_src: yes` to copy a file within EC2. |
| Advanced | Validate an Nginx configuration before replacing it. |
| Real-world | Deploy a Spring Boot JAR and create its systemd service. |

---

## 20. Important Ansible Modules – Your Learning Roadmap

You have covered these modules so far:

| Module | Purpose |
|---|---|
| `file` | Create, delete and manage files/directories |
| `apt` | Install and remove packages |
| `copy` | Copy files from controller to remote servers |
| `service` | Manage Linux services |
| `systemd` | Manage systemd services |
| `uri` | Interact with APIs |
| `docker_container` | Manage Docker containers |

### What should you learn next?

My recommendation is the **Template module (`ansible.builtin.template`)**.

Why?

Imagine you have 10 EC2 instances and each one needs a different configuration:

- Different application ports.
- Different database endpoints.
- Different environment names.
- Different server names.

The Copy module transfers the same static file, whereas the Template module dynamically generates configuration files using variables.

This is extremely useful for production DevOps automation.
