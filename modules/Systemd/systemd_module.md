# Ansible Systemd Module – Complete Guide (Beginner to Advanced)

The **Ansible Systemd Module** is one of the most important modules for DevOps engineers. It is used to manage Linux services through `systemd` on remote servers.

As a DevOps Engineer, you will use it regularly to:

- Start services.
- Stop services.
- Restart services.
- Reload services.
- Enable services at boot.
- Disable services at boot.
- Check service status.
- Manage failed services.
- Reload systemd configuration.
- Manage application services.
- Configure services to start automatically after server reboot.

For example, after installing Nginx using the APT module, you can use the Systemd module to start and enable Nginx.

Let's understand everything from beginner to advanced, with practical examples using both **Ad-hoc commands and Playbooks**.

---

# 1. What is systemd?

Before understanding the Ansible module, let's understand systemd.

`systemd` is a system and service manager used by many modern Linux distributions.

Examples:

- Ubuntu
- Debian
- Amazon Linux
- RHEL
- CentOS
- Rocky Linux

It is responsible for managing system services and other system resources.

Examples of services:

| Service | Purpose |
|---|---|
| nginx | Web server |
| ssh | Remote SSH access |
| docker | Container management |
| jenkins | CI/CD automation |
| mysql | Database |
| postgresql | Database |
| cron | Scheduled jobs |
| mongod | MongoDB |
| redis-server | Redis |

We can manage these services using the Linux `systemctl` command.

### Common Linux systemctl commands

```bash
# Start a service
sudo systemctl start nginx

# Stop a service
sudo systemctl stop nginx

# Restart a service
sudo systemctl restart nginx

# Reload a service
sudo systemctl reload nginx

# Check service status
sudo systemctl status nginx

# Enable service at boot
sudo systemctl enable nginx

# Disable service at boot
sudo systemctl disable nginx

# Enable and start service
sudo systemctl enable --now nginx

# Check whether service is enabled
sudo systemctl is-enabled nginx

# Check whether service is active
sudo systemctl is-active nginx

# Reload systemd manager configuration
sudo systemctl daemon-reload
```

These are the Linux commands that the Ansible Systemd module helps automate.

---

# 2. What is the Ansible Systemd Module?

The Ansible Systemd module is used to manage systemd services on remote Linux servers.

Its fully qualified module name is:

```text
ansible.builtin.systemd_service
```

You may also see:

```text
ansible.builtin.systemd
```

**Important:** `ansible.builtin.systemd` is an alias of `ansible.builtin.systemd_service`.

For new playbooks, I recommend using:

```yaml
ansible.builtin.systemd_service:
```

Official documentation:

[Ansible Systemd Service Module Documentation](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/systemd_service_module.html?utm_source=chatgpt.com)

---

# 3. Basic Syntax

### A. Ad-hoc command

```bash
ansible all -i inventory.ini -m systemd_service -a "name=nginx state=started" -b
```

Explanation:

| Parameter | Meaning |
|---|---|
| `ansible` | Ansible command |
| `all` | All managed hosts |
| `-i inventory.ini` | Inventory file |
| `-m` | Module |
| `systemd_service` | Systemd module |
| `-a` | Module arguments |
| `name=nginx` | Service name |
| `state=started` | Desired service state |
| `-b` | Execute with sudo |

### B. Playbook

Create a file called `systemd.yml`.

```yaml
---
- name: Systemd Module Example
  hosts: all
  become: yes

  tasks:

    - name: Start Nginx service
      ansible.builtin.systemd_service:
        name: nginx
        state: started
```

Execute:

```bash
ansible-playbook -i inventory.ini systemd.yml
```

---

# 4. Understanding All Important Systemd Parameters

Before practical examples, understand the important parameters.

| Parameter | Purpose |
|---|---|
| `name` | Service name |
| `state` | Desired service state |
| `enabled` | Enable or disable service at boot |
| `daemon_reload` | Reload systemd manager configuration |
| `daemon_reexec` | Reexecute the systemd manager |
| `masked` | Mask or unmask a service |
| `scope` | Specify system, user or global service scope |
| `no_block` | Do not wait for the service operation to finish |
| `force` | Force symlink operations for enable/disable |
| `user` | Connect to a user service manager |

The most important parameters for everyday DevOps work are:

1. `name`
2. `state`
3. `enabled`
4. `daemon_reload`
5. `masked`

Let's understand each one.

---

# 5. Understanding STATE Parameter

The `state` parameter specifies what action Ansible should perform on the service.

The main state values are:

| State | Meaning |
|---|---|
| `started` | Start the service |
| `stopped` | Stop the service |
| `restarted` | Restart the service |
| `reloaded` | Reload service configuration |

Let's understand each practically.

## 5.1 STATE = started

Used to start a service.

Linux command:

```bash
sudo systemctl start nginx
```

### A. Ad-hoc

```bash
ansible all -i inventory.ini -m systemd_service -a "name=nginx state=started" -b
```

### B. Playbook

```yaml
---
- name: Start Nginx
  hosts: all
  become: yes

  tasks:

    - name: Start nginx service
      ansible.builtin.systemd_service:
        name: nginx
        state: started
```

What happens?

1. Ansible connects to the remote server.
2. Checks the current Nginx service state.
3. If Nginx is stopped, it starts the service.
4. If Nginx is already running, it does nothing.

**Important:** `state: started` is idempotent.

Running the same playbook multiple times does not unnecessarily restart the service.

---

## 5.2 STATE = stopped

Used to stop a running service.

Linux command:

```bash
sudo systemctl stop nginx
```

### A. Ad-hoc

```bash
ansible all -i inventory.ini -m systemd_service -a "name=nginx state=stopped" -b
```

### B. Playbook

```yaml
---
- name: Stop Nginx
  hosts: all
  become: yes

  tasks:

    - name: Stop nginx service
      ansible.builtin.systemd_service:
        name: nginx
        state: stopped
```

What happens?

- If Nginx is running, Ansible stops it.
- If Nginx is already stopped, no additional action is needed.

---

## 5.3 STATE = restarted

Used to restart a service.

Linux command:

```bash
sudo systemctl restart nginx
```

### A. Ad-hoc

```bash
ansible all -i inventory.ini -m systemd_service -a "name=nginx state=restarted" -b
```

### B. Playbook

```yaml
---
- name: Restart Nginx
  hosts: all
  become: yes

  tasks:

    - name: Restart nginx service
      ansible.builtin.systemd_service:
        name: nginx
        state: restarted
```

**Important difference:**

Unlike `started` and `stopped`, `restarted` always restarts the service when the task executes.

### Real-time scenario

Suppose you updated your Nginx configuration.

You want Nginx to restart to apply the configuration.

```yaml
- name: Restart nginx
  ansible.builtin.systemd_service:
    name: nginx
    state: restarted
```

However, restarting a production service unnecessarily can cause downtime.

For configuration changes, `reloaded` is often preferable when the service supports reload.

---

## 5.4 STATE = reloaded

Used to reload service configuration without performing a complete service restart.

Linux command:

```bash
sudo systemctl reload nginx
```

### A. Ad-hoc

```bash
ansible all -i inventory.ini -m systemd_service -a "name=nginx state=reloaded" -b
```

### B. Playbook

```yaml
---
- name: Reload Nginx
  hosts: all
  become: yes

  tasks:

    - name: Reload nginx configuration
      ansible.builtin.systemd_service:
        name: nginx
        state: reloaded
```

### Restart vs Reload

| Restart | Reload |
|---|---|
| Stops and starts the service | Reloads service configuration |
| Can interrupt active connections | Often avoids a full service restart |
| Used when a restart is required | Used when service supports configuration reload |

**Important:** The service must support reload. Not every service supports it.

---

# 6. Understanding enabled Parameter

This is one of the most important concepts in systemd.

First, understand the difference between:

- Starting a service.
- Enabling a service.

### What is starting?

Starting means the service runs now.

Example:

```bash
sudo systemctl start nginx
```

### What is enabling?

Enabling means the service is configured to start automatically when the system boots.

Example:

```bash
sudo systemctl enable nginx
```

### Difference

| Operation | Meaning |
|---|---|
| `started` | Run service now |
| `enabled` | Automatically start service during boot |
| `stopped` | Stop service now |
| `disabled` | Prevent automatic startup during boot |

## 6.1 Enable a service

Linux:

```bash
sudo systemctl enable nginx
```

### A. Ad-hoc

```bash
ansible all -i inventory.ini -m systemd_service -a "name=nginx enabled=yes" -b
```

### B. Playbook

```yaml
---
- name: Enable Nginx
  hosts: all
  become: yes

  tasks:

    - name: Enable nginx at boot
      ansible.builtin.systemd_service:
        name: nginx
        enabled: yes
```

This does not necessarily start Nginx immediately.

It configures automatic startup during boot.

## 6.2 Disable a service

Linux:

```bash
sudo systemctl disable nginx
```

Ad-hoc:

```bash
ansible all -i inventory.ini -m systemd_service -a "name=nginx enabled=no" -b
```

Playbook:

```yaml
---
- name: Disable Nginx
  hosts: all
  become: yes

  tasks:

    - name: Disable nginx at boot
      ansible.builtin.systemd_service:
        name: nginx
        enabled: no
```

This prevents automatic startup at boot but does not necessarily stop an already-running service.

## 6.3 Start and enable together

This is one of the most frequently used combinations in real-world DevOps.

Linux:

```bash
sudo systemctl enable --now nginx
```

Ad-hoc:

```bash
ansible all -i inventory.ini -m systemd_service -a "name=nginx state=started enabled=yes" -b
```

Playbook:

```yaml
---
- name: Start and Enable Nginx
  hosts: all
  become: yes

  tasks:

    - name: Start and enable nginx
      ansible.builtin.systemd_service:
        name: nginx
        state: started
        enabled: yes
```

**Remember this command.** It is extremely common in DevOps automation.

---

# 7. Understanding daemon_reload

This is another very important parameter.

First, understand how systemd works.

Systemd uses unit files to understand how services should run.

Examples:

```text
/etc/systemd/system/myapp.service
/lib/systemd/system/nginx.service
```

Suppose you create a new service file:

```text
/etc/systemd/system/myapp.service
```

Systemd might not automatically recognize the new configuration.

You need to reload the systemd manager configuration.

Linux command:

```bash
sudo systemctl daemon-reload
```

### A. Ad-hoc

```bash
ansible all -i inventory.ini -m systemd_service -a "daemon_reload=yes" -b
```

### B. Playbook

```yaml
---
- name: Reload Systemd Configuration
  hosts: all
  become: yes

  tasks:

    - name: Reload systemd daemon
      ansible.builtin.systemd_service:
        daemon_reload: yes
```

### When do we use daemon_reload?

Use it when:

- You create a new systemd service file.
- You modify an existing systemd service file.
- You delete a systemd service file.
- You change systemd unit configuration.

**Important difference:**

| Command | Purpose |
|---|---|
| `systemctl daemon-reload` | Reload systemd unit definitions |
| `systemctl reload nginx` | Reload Nginx application configuration |
| `systemctl restart nginx` | Restart Nginx service |

These three operations are completely different.

---

# 8. Understanding masked Parameter

This is an advanced systemd concept.

What is masking?

Masking prevents a service from being started manually or automatically.

Even if someone runs:

```bash
sudo systemctl start nginx
```

systemd will refuse to start the masked service.

### A. Mask a service

Linux:

```bash
sudo systemctl mask nginx
```

Ad-hoc:

```bash
ansible all -i inventory.ini -m systemd_service -a "name=nginx masked=yes" -b
```

Playbook:

```yaml
---
- name: Mask Nginx
  hosts: all
  become: yes

  tasks:

    - name: Mask nginx service
      ansible.builtin.systemd_service:
        name: nginx
        masked: yes
```

### B. Unmask a service

Linux:

```bash
sudo systemctl unmask nginx
```

Ad-hoc:

```bash
ansible all -i inventory.ini -m systemd_service -a "name=nginx masked=no" -b
```

Playbook:

```yaml
---
- name: Unmask Nginx
  hosts: all
  become: yes

  tasks:

    - name: Unmask nginx service
      ansible.builtin.systemd_service:
        name: nginx
        masked: no
```

### Enabled vs Disabled vs Masked

| Operation | Meaning |
|---|---|
| Enabled | Starts automatically during boot |
| Disabled | Does not automatically start during boot |
| Masked | Prevents service from being started |

**Real-time use:** Masking is useful when you want to completely prevent an unwanted service from starting.

Be careful when masking critical services.

---

# 9. Understanding no_block

Normally, Ansible waits for a service operation to complete.

But sometimes you want Ansible to request the operation and continue without waiting for completion.

That's where `no_block` is used.

Example:

```yaml
---
- name: Start Service Without Waiting
  hosts: all
  become: yes

  tasks:

    - name: Start nginx asynchronously through systemd
      ansible.builtin.systemd_service:
        name: nginx
        state: started
        no_block: yes
```

Ad-hoc:

```bash
ansible all -i inventory.ini -m systemd_service -a "name=nginx state=started no_block=yes" -b
```

**Important:** This does not guarantee that the service has successfully started when Ansible moves to the next task.

Use it only when asynchronous service activation is appropriate.

---

# 10. Understanding daemon_reexec

This is an advanced parameter.

It asks systemd to reexecute its own manager process.

Linux:

```bash
sudo systemctl daemon-reexec
```

Ansible:

```yaml
---
- name: Reexecute Systemd Manager
  hosts: all
  become: yes

  tasks:

    - name: Reexecute systemd
      ansible.builtin.systemd_service:
        daemon_reexec: yes
```

Difference:

| daemon_reload | daemon_reexec |
|---|---|
| Reloads unit definitions | Reexecutes the systemd manager |
| Commonly used after changing service files | Advanced system maintenance operation |
| Used frequently in deployment automation | Used less frequently |

In normal application deployments, `daemon_reload` is generally what you need.

---

# 11. Understanding force

The `force` parameter controls whether systemd symlink operations should be forced when enabling or disabling services.

Example:

```yaml
---
- name: Force Enable Nginx
  hosts: all
  become: yes

  tasks:

    - name: Force enable nginx
      ansible.builtin.systemd_service:
        name: nginx
        enabled: yes
        force: yes
```

Use this carefully because it can replace existing enablement symlinks.

---

# 12. Understanding Service Status

You might want to check whether Nginx is running.

Linux command:

```bash
sudo systemctl status nginx
```

For a quick check:

```bash
sudo systemctl is-active nginx
```

However, the Ansible systemd module does not provide a dedicated `status` state.

For status checks, you can use the `command` module or inspect service facts.

### A. Ad-hoc

```bash
ansible all -i inventory.ini -m command -a "systemctl is-active nginx"
```

Check whether enabled:

```bash
ansible all -i inventory.ini -m command -a "systemctl is-enabled nginx"
```

### B. Playbook

```yaml
---
- name: Check Nginx Status
  hosts: all
  become: yes

  tasks:

    - name: Check nginx service status
      ansible.builtin.command:
        cmd: systemctl is-active nginx
      register: nginx_status
      changed_when: false
      failed_when: false

    - name: Display nginx status
      ansible.builtin.debug:
        msg: "Nginx status is {{ nginx_status.stdout }}"
```

Possible output:

```text
Nginx status is active
```

Other possible values include:

```text
active
inactive
failed
unknown
```

We used:

```yaml
changed_when: false
```

Because checking service status doesn't change anything.

We used:

```yaml
failed_when: false
```

Because `systemctl is-active` returns a non-zero exit code when the service is inactive.

This allows us to display the result without failing the playbook.

---

# 13. Understanding systemd Unit Files

This is extremely important for real-world DevOps work.

Systemd manages services using unit files.

For example, suppose you have a Java Spring Boot application.

You want it to run as a background service.

Instead of manually running:

```bash
java -jar application.jar
```

You can create a systemd service.

Example:

```text
/etc/systemd/system/myapp.service
```

Contents:

```ini
[Unit]
Description=My Spring Boot Application
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/opt/myapp
ExecStart=/usr/bin/java -jar /opt/myapp/application.jar
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Let's understand every section.

### [Unit]

```ini
[Unit]
Description=My Spring Boot Application
After=network.target
```

- `Description`: Service description.
- `After`: Specifies startup ordering relative to another unit.

### [Service]

```ini
[Service]
User=ubuntu
WorkingDirectory=/opt/myapp
ExecStart=/usr/bin/java -jar /opt/myapp/application.jar
Restart=always
RestartSec=10
```

| Parameter | Meaning |
|---|---|
| `User` | Linux user running the application |
| `WorkingDirectory` | Application directory |
| `ExecStart` | Command to start application |
| `Restart` | Restart policy |
| `RestartSec` | Delay before restart |

### [Install]

```ini
[Install]
WantedBy=multi-user.target
```

This specifies the target under which the service should be enabled.

Now let's automate the complete process using Ansible.

---

# 14. Real-Time DevOps Project: Deploy a Java Application as a Systemd Service

This is a very important practical scenario.

Imagine your manager gives you the following task:

Deploy a Spring Boot application on three Ubuntu EC2 instances.

Requirements:

1. Install Java.
2. Create `/opt/myapp`.
3. Copy `application.jar`.
4. Create `myapp.service`.
5. Reload systemd.
6. Start the application.
7. Enable the application at boot.
8. Restart the application automatically if it crashes.

We will combine these modules:

- APT
- File
- Copy
- Template
- Systemd

### Step 1: Create directory structure

```bash
mkdir ansible-systemd-project
cd ansible-systemd-project
```

Project structure:

```text
ansible-systemd-project/
│
├── inventory.ini
├── deploy.yml
│
├── files/
│   └── application.jar
│
└── templates/
    └── myapp.service.j2
```

### Step 2: Inventory

`inventory.ini`

```ini
[appservers]
172.31.30.27
172.31.30.28
172.31.30.29

[appservers:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=devops.pem
```

### Step 3: Create the systemd template

`templates/myapp.service.j2`

```ini
[Unit]
Description=My Spring Boot Application
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/opt/myapp
ExecStart=/usr/bin/java -jar /opt/myapp/application.jar
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

### Step 4: Create the Playbook

`deploy.yml`

```yaml
---
- name: Deploy Java Application Using Systemd
  hosts: appservers
  become: yes

  tasks:

    - name: Update APT repositories
      ansible.builtin.apt:
        update_cache: yes
        cache_valid_time: 3600

    - name: Install Java
      ansible.builtin.apt:
        name: openjdk-21-jre-headless
        state: present

    - name: Create application directory
      ansible.builtin.file:
        path: /opt/myapp
        state: directory
        owner: ubuntu
        group: ubuntu
        mode: '0755'

    - name: Copy application JAR
      ansible.builtin.copy:
        src: files/application.jar
        dest: /opt/myapp/application.jar
        owner: ubuntu
        group: ubuntu
        mode: '0644'

    - name: Create systemd service file
      ansible.builtin.template:
        src: templates/myapp.service.j2
        dest: /etc/systemd/system/myapp.service
        owner: root
        group: root
        mode: '0644'

    - name: Reload systemd daemon
      ansible.builtin.systemd_service:
        daemon_reload: yes

    - name: Start and enable application
      ansible.builtin.systemd_service:
        name: myapp
        state: started
        enabled: yes
```

### Step 5: Execute

```bash
ansible-playbook -i inventory.ini deploy.yml
```

### Step 6: Verify

On the remote server:

```bash
sudo systemctl status myapp
```

Check whether enabled:

```bash
sudo systemctl is-enabled myapp
```

Check application logs:

```bash
sudo journalctl -u myapp
```

Follow live logs:

```bash
sudo journalctl -u myapp -f
```

Check the last 100 log lines:

```bash
sudo journalctl -u myapp -n 100
```

**Important production improvement:** The above playbook should also restart the application when its JAR or service definition changes. We will implement that using handlers in the next section.

---

# 15. Understanding Handlers with Systemd

This is one of the most important Ansible concepts.

Suppose you deploy an application.

You don't want to restart the application every time you execute the playbook.

You only want to restart it when:

- The application JAR changes.
- The systemd service configuration changes.

For this, we use **handlers**.

### What is a handler?

A handler is a special task that executes only when another task notifies it.

Example:

```yaml
---
- name: Deploy Application
  hosts: appservers
  become: yes

  tasks:

    - name: Copy application JAR
      ansible.builtin.copy:
        src: files/application.jar
        dest: /opt/myapp/application.jar
        owner: ubuntu
        group: ubuntu
        mode: '0644'
      notify: Restart myapp

    - name: Deploy systemd service
      ansible.builtin.template:
        src: templates/myapp.service.j2
        dest: /etc/systemd/system/myapp.service
        mode: '0644'
      notify:
        - Reload systemd
        - Restart myapp

  handlers:

    - name: Reload systemd
      ansible.builtin.systemd_service:
        daemon_reload: yes

    - name: Restart myapp
      ansible.builtin.systemd_service:
        name: myapp
        state: restarted
```

### How does this work?

First execution:

```text
Application JAR copied
       |
       v
Service file created
       |
       v
Handlers notified
       |
       v
Systemd daemon reloaded
       |
       v
Application restarted
```

Second execution, when nothing has changed:

```text
Application JAR unchanged
       |
       v
Service file unchanged
       |
       v
No handlers triggered
       |
       v
No unnecessary restart
```

**This is an important production DevOps practice.**

Note: In this example, ensure the service is started and enabled as part of your normal tasks. The handlers only manage changes.

---

# 16. Understanding systemd Service Facts

Ansible also provides a module to gather information about services.

The module is:

```yaml
ansible.builtin.service_facts
```

It helps retrieve service information from managed servers.

Example:

```yaml
---
- name: Get Service Information
  hosts: all
  become: yes

  tasks:

    - name: Gather service facts
      ansible.builtin.service_facts:

    - name: Display nginx service information
      ansible.builtin.debug:
        var: ansible_facts.services['nginx.service']
```

This provides information about the service, such as its state and whether it is enabled, depending on the service manager and available system information.

You can also check whether Nginx is running:

```yaml
---
- name: Check Nginx
  hosts: all

  tasks:

    - name: Gather service facts
      ansible.builtin.service_facts:

    - name: Display Nginx status
      ansible.builtin.debug:
        msg: "Nginx is {{ ansible_facts.services['nginx.service'].state }}"
      when: "'nginx.service' in ansible_facts.services"
```

This is useful when managing multiple services across multiple servers.

---

# 17. Difference Between Service Module and Systemd Module

This is a frequently asked interview question.

Ansible provides two modules:

1. `ansible.builtin.service`
2. `ansible.builtin.systemd_service`

### Service module

The service module is a generic module used to manage services across different service managers.

Example:

```yaml
- name: Start Nginx
  ansible.builtin.service:
    name: nginx
    state: started
```

### Systemd module

The systemd module specifically manages services through systemd.

Example:

```yaml
- name: Start Nginx
  ansible.builtin.systemd_service:
    name: nginx
    state: started
```

### Comparison

| Feature | Service | Systemd |
|---|---|---|
| Module name | `ansible.builtin.service` | `ansible.builtin.systemd_service` |
| Generic service management | Yes | No |
| Systemd-specific features | Limited | Yes |
| Start service | Yes | Yes |
| Stop service | Yes | Yes |
| Restart service | Yes | Yes |
| Enable at boot | Yes | Yes |
| Daemon reload | No | Yes |
| Mask service | No | Yes |
| Daemon reexec | No | Yes |

**My recommendation:** When you know your managed servers use systemd, use `systemd_service` because it provides systemd-specific capabilities.

---

# 18. Important Systemd Ad-hoc Commands Cheat Sheet

Assume your inventory file is `inventory.ini`.

| Operation | Ad-hoc command |
|---|---|
| Start Nginx | `ansible all -i inventory.ini -m systemd_service -a "name=nginx state=started" -b` |
| Stop Nginx | `ansible all -i inventory.ini -m systemd_service -a "name=nginx state=stopped" -b` |
| Restart Nginx | `ansible all -i inventory.ini -m systemd_service -a "name=nginx state=restarted" -b` |
| Reload Nginx | `ansible all -i inventory.ini -m systemd_service -a "name=nginx state=reloaded" -b` |
| Enable Nginx | `ansible all -i inventory.ini -m systemd_service -a "name=nginx enabled=yes" -b` |
| Disable Nginx | `ansible all -i inventory.ini -m systemd_service -a "name=nginx enabled=no" -b` |
| Start and enable | `ansible all -i inventory.ini -m systemd_service -a "name=nginx state=started enabled=yes" -b` |
| Stop and disable | `ansible all -i inventory.ini -m systemd_service -a "name=nginx state=stopped enabled=no" -b` |
| Reload systemd | `ansible all -i inventory.ini -m systemd_service -a "daemon_reload=yes" -b` |
| Mask service | `ansible all -i inventory.ini -m systemd_service -a "name=nginx masked=yes" -b` |
| Unmask service | `ansible all -i inventory.ini -m systemd_service -a "name=nginx masked=no" -b` |

---

# 19. Important Interview Questions and Answers

### Q1. What is systemd?

Systemd is a system and service manager used by modern Linux distributions to manage services, processes and system initialization.

### Q2. What is the Ansible Systemd module?

It is used to manage systemd services on remote Linux servers, including starting, stopping, restarting, enabling and disabling services.

### Q3. What is the difference between started and enabled?

`started` starts the service immediately, whereas `enabled` configures the service to start automatically during system boot.

### Q4. What is the difference between restart and reload?

Restart stops and starts the service again, whereas reload asks the service to reload its configuration without a complete restart, provided the service supports it.

### Q5. What is daemon_reload?

It reloads systemd's unit configuration after creating, modifying or deleting service unit files.

### Q6. What is the difference between daemon_reload and reload?

`daemon_reload` reloads systemd's service definitions, whereas `reload` reloads an application's configuration.

### Q7. What is a systemd unit file?

A unit file defines how systemd should manage a service, including its description, dependencies, startup command and restart policy.

### Q8. What is enabled=yes?

It configures a service to start automatically when the system boots.

### Q9. What is masked?

Masking prevents a service from being started manually or automatically.

### Q10. What is the difference between service and systemd modules?

The service module provides generic service management, whereas systemd_service provides systemd-specific functionality.

### Q11. What is a handler in Ansible?

A handler is a special task triggered by another task using `notify`. It is commonly used to restart services only when configuration files change.

### Q12. What is no_block?

It requests a service operation without waiting for the operation to finish.

### Q13. How do you check whether a service is running?

```bash
systemctl is-active nginx
```

### Q14. How do you check whether a service starts automatically after reboot?

```bash
systemctl is-enabled nginx
```

### Q15. How do you view application logs managed by systemd?

```bash
journalctl -u myapp
```

---

# 20. Practice Exercises – Try Yourself

Use your existing Ansible controller and EC2 managed Ubuntu instances.

### Level 1 – Beginner

1. Start Nginx.
2. Stop Nginx.
3. Restart Nginx.
4. Reload Nginx.
5. Enable Nginx at boot.
6. Disable Nginx at boot.
7. Start and enable Docker.
8. Check Nginx status.

### Level 2 – Intermediate

1. Install Nginx using APT.
2. Start Nginx using systemd.
3. Enable Nginx at boot.
4. Restart Nginx using a playbook.
5. Reload systemd configuration.
6. Mask Nginx.
7. Unmask Nginx.
8. Retrieve service information using `service_facts`.

### Level 3 – Advanced

Create a playbook that:

1. Installs Java.
2. Creates `/opt/myapp`.
3. Copies a Java application JAR.
4. Creates a systemd service file.
5. Reloads systemd.
6. Starts the Java application.
7. Enables the application at boot.
8. Configures automatic restart if the application crashes.
9. Uses handlers to restart the application only when the JAR or service configuration changes.
10. Displays the application service status.

---

# 21. What Should You Learn Next?

Now you have learned three important Ansible modules:

| Module | Purpose |
|---|---|
| File | Manage files, directories and permissions |
| APT | Install and manage software packages |
| Systemd | Start, stop, restart and enable services |

Your next learning sequence should be:

| Order | Module | Why it is important |
|---|---|---|
| 1 | Copy | Copy files to remote servers |
| 2 | Template | Generate dynamic configuration files |
| 3 | User | Create and manage Linux users |
| 4 | Group | Manage Linux groups |
| 5 | Command | Execute Linux commands |
| 6 | Shell | Execute shell commands |
| 7 | Stat | Check file information |
| 8 | Get_url | Download files |
| 9 | Git | Clone Git repositories |
| 10 | Service Facts | Gather service information |

### Final real-world DevOps understanding

Consider a typical application deployment:

```text
              ANSIBLE CONTROLLER
                      |
                      |
                MANAGED EC2
                      |
          +-----------+-----------+
          |           |           |
         APT         FILE        COPY
          |           |           |
     Install Java  Create dir   Deploy JAR
          |           |           |
          +-----------+-----------+
                      |
                  TEMPLATE
                      |
             Create myapp.service
                      |
                 SYSTEMD
                      |
              daemon_reload
                      |
                state: started
                      |
                enabled: yes
                      |
               APPLICATION RUNNING
```

**One important thing to remember as a DevOps Engineer:**

Installing an application does not automatically mean it is running, and running an application does not automatically mean it will start after a server reboot.

That's why we combine:

```yaml
ansible.builtin.apt:
  name: nginx
  state: present
```

with:

```yaml
ansible.builtin.systemd_service:
  name: nginx
  state: started
  enabled: yes
```

This combination is fundamental to Linux server provisioning and application deployment using Ansible.
