# Ansible APT Module – Complete Guide (Beginner to Advanced)

The **Ansible APT Module (`ansible.builtin.apt`)** is one of the most important modules used by DevOps engineers to manage software packages on Ubuntu and Debian-based Linux servers.

As a DevOps Engineer, you will frequently use this module to:

- Install packages.
- Remove packages.
- Update package repositories.
- Upgrade installed packages.
- Install specific package versions.
- Install multiple packages.
- Manage package dependencies.
- Install packages from `.deb` files.
- Clean unused packages.
- Perform system updates.

I'll explain everything from beginner to advanced, with practical examples in both **Ad-hoc commands and Playbook styles**.

---

# 1. What is the Ansible APT Module?

APT stands for **Advanced Package Tool**.

It is the default package management system used in Debian-based Linux distributions.

Examples:

- Ubuntu
- Debian
- Linux Mint

The Ansible APT module automates package management on remote Linux servers.

Its official module name is:

```text
ansible.builtin.apt
```

### Linux commands vs Ansible APT module

| Linux command | Ansible APT module |
|---|---|
| `apt update` | `update_cache: yes` |
| `apt upgrade` | `upgrade: yes` |
| `apt install nginx` | `name: nginx state: present` |
| `apt remove nginx` | `name: nginx state: absent` |
| `apt purge nginx` | `name: nginx state: absent purge: yes` |
| `apt autoremove` | `autoremove: yes` |
| `apt clean` | `clean: yes` |
| `apt install nginx=version` | `name: nginx=version state: present` |
| `apt-mark hold nginx` | `state: hold` |

**Important:** APT is specifically for Debian-based systems. For Amazon Linux, RHEL, CentOS and Rocky Linux, you generally use the `dnf` or `yum` module.

Official documentation: [Ansible APT Module Documentation](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/apt_module.html?utm_source=chatgpt.com)

---

# 2. Basic Syntax

### A. Ad-hoc command syntax

```bash
ansible all -i inventory.ini -m ansible.builtin.apt -a "name=nginx state=present" -b
```

Explanation:

| Parameter | Meaning |
|---|---|
| `ansible` | Ansible command |
| `all` | Execute against all inventory hosts |
| `-i inventory.ini` | Inventory file |
| `-m` | Specify module |
| `ansible.builtin.apt` | APT module |
| `-a` | Module arguments |
| `name=nginx` | Package name |
| `state=present` | Ensure package is installed |
| `-b` | Enable privilege escalation (sudo) |

### B. Playbook syntax

Create a file named `apt.yml`.

```yaml
---
- name: APT Module Example
  hosts: all
  become: yes

  tasks:

    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: yes
```

Execute:

```bash
ansible-playbook -i inventory.ini apt.yml
```

**Why do we use `become: yes`?**

Installing or removing software requires administrative privileges.

Ansible uses sudo to execute these operations as root.

---

# 3. Understanding All Important APT Parameters

Before going into practical examples, understand these parameters.

| Parameter | Purpose |
|---|---|
| `name` | Package name |
| `state` | Desired package state |
| `update_cache` | Update APT repository information |
| `cache_valid_time` | Update cache only when older than specified seconds |
| `upgrade` | Upgrade installed packages |
| `autoremove` | Remove unnecessary dependencies |
| `autoclean` | Remove outdated package files |
| `clean` | Clear downloaded package files |
| `purge` | Remove configuration files when removing packages |
| `force_apt_get` | Force use of apt-get instead of aptitude |
| `default_release` | Specify the default package release |
| `deb` | Install a local or remote `.deb` package |
| `dpkg_options` | Configure dpkg installation options |
| `allow_unauthenticated` | Allow unauthenticated packages |
| `only_upgrade` | Upgrade a package only if already installed |
| `install_recommends` | Install recommended packages |
| `policy_rc_d` | Control service startup during package installation |
| `lock_timeout` | Wait for the APT lock |

Let's understand them practically.

---

# 4. Understanding STATE Parameter

This is one of the most important concepts in the APT module.

The commonly used state values are:

| State | Meaning |
|---|---|
| `present` | Ensure package is installed |
| `latest` | Ensure package is at the latest available version |
| `absent` | Ensure package is removed |
| `build-dep` | Install build dependencies |
| `fixed` | Attempt to correct broken dependencies |
| `held` | Keep package at its current version |

Let's understand each one.

## 4.1 STATE = present

Used to install a package if it is not already installed.

### Linux command

```bash
sudo apt install nginx
```

### A. Ad-hoc

```bash
ansible all -i inventory.ini -m apt -a "name=nginx state=present" -b
```

### B. Playbook

```yaml
---
- name: Install Nginx
  hosts: all
  become: yes

  tasks:

    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present
```

What happens?

1. Ansible connects to remote servers.
2. Checks whether Nginx is installed.
3. If Nginx is not installed, it installs it.
4. If Nginx is already installed, it does nothing.

**Important:** `present` does not guarantee that the package is the latest version.

It only guarantees that the package is installed.

---

## 4.2 STATE = latest

Used to install or upgrade a package to the latest available version.

### Linux command

```bash
sudo apt update
sudo apt install nginx
```

### A. Ad-hoc

```bash
ansible all -i inventory.ini -m apt -a "name=nginx state=latest update_cache=yes" -b
```

### B. Playbook

```yaml
---
- name: Install Latest Nginx
  hosts: all
  become: yes

  tasks:

    - name: Install latest nginx
      ansible.builtin.apt:
        name: nginx
        state: latest
        update_cache: yes
```

**Difference between present and latest:**

| present | latest |
|---|---|
| Installs if missing | Installs if missing |
| Does not upgrade existing package | Upgrades existing package if newer version is available |
| Useful for maintaining a specific installed state | Useful for updating packages |

**Real-time DevOps tip:**

For production environments, use `present` when you want predictable package installation.

Use `latest` when you intentionally want to upgrade packages.

---

## 4.3 STATE = absent

Used to uninstall packages.

### Linux command

```bash
sudo apt remove nginx
```

### A. Ad-hoc

```bash
ansible all -i inventory.ini -m apt -a "name=nginx state=absent" -b
```

### B. Playbook

```yaml
---
- name: Remove Nginx
  hosts: all
  become: yes

  tasks:

    - name: Uninstall nginx
      ansible.builtin.apt:
        name: nginx
        state: absent
```

This removes the package but normally leaves its configuration files behind.

### Remove package and configuration files

Linux command:

```bash
sudo apt purge nginx
```

Ansible Ad-hoc:

```bash
ansible all -i inventory.ini -m apt -a "name=nginx state=absent purge=yes" -b
```

Playbook:

```yaml
---
- name: Purge Nginx
  hosts: all
  become: yes

  tasks:

    - name: Remove nginx and configuration files
      ansible.builtin.apt:
        name: nginx
        state: absent
        purge: yes
```

**Difference:**

- `remove` removes the application package.
- `purge` removes the application package and its package-managed configuration files.

---

## 4.4 STATE = build-dep

Used to install the dependencies required to build a particular package from source.

Linux command:

```bash
sudo apt build-dep nginx
```

### A. Ad-hoc

```bash
ansible all -i inventory.ini -m apt -a "name=nginx state=build-dep" -b
```

### B. Playbook

```yaml
---
- name: Install Nginx Build Dependencies
  hosts: all
  become: yes

  tasks:

    - name: Install build dependencies
      ansible.builtin.apt:
        name: nginx
        state: build-dep
        update_cache: yes
```

**Important:** Your APT repository configuration must have the appropriate source repositories enabled, such as `deb-src`, for build dependency operations.

---

## 4.5 STATE = fixed

Used to attempt to correct broken dependencies.

Linux equivalent:

```bash
sudo apt-get install -f
```

### A. Ad-hoc

```bash
ansible all -i inventory.ini -m apt -a "state=fixed" -b
```

### B. Playbook

```yaml
---
- name: Fix Broken Package Dependencies
  hosts: all
  become: yes

  tasks:

    - name: Fix broken dependencies
      ansible.builtin.apt:
        state: fixed
```

This is useful when a package installation has left the system with broken dependencies.

Be careful when running dependency repairs on production servers because APT may install or remove packages to resolve dependency problems.

---

## 4.6 STATE = held

This requires a little clarification.

In Ansible's APT module, the documented state for holding a package is `held`.

It prevents normal package upgrades from changing that package.

### Linux command

```bash
sudo apt-mark hold nginx
```

### A. Ad-hoc

```bash
ansible all -i inventory.ini -m apt -a "name=nginx state=held" -b
```

### B. Playbook

```yaml
---
- name: Hold Nginx Package
  hosts: all
  become: yes

  tasks:

    - name: Hold nginx package
      ansible.builtin.apt:
        name: nginx
        state: held
```

To remove the hold:

Linux:

```bash
sudo apt-mark unhold nginx
```

Ansible:

```yaml
- name: Unhold nginx
  ansible.builtin.dpkg_selections:
    name: nginx
    selection: install
```

**Note:** `held` is supported by current versions of the APT module. Check your installed Ansible version if you encounter compatibility issues.

---

# 5. Understanding update_cache

This is one of the most frequently used APT parameters.

First, understand what happens when you run:

```bash
sudo apt update
```

APT downloads the latest package information from configured repositories.

It does not upgrade the installed packages.

### Ad-hoc

```bash
ansible all -i inventory.ini -m apt -a "update_cache=yes" -b
```

### Playbook

```yaml
---
- name: Update APT Cache
  hosts: all
  become: yes

  tasks:

    - name: Update package repositories
      ansible.builtin.apt:
        update_cache: yes
```

### Install Nginx after updating repositories

```yaml
---
- name: Update Repositories and Install Nginx
  hosts: all
  become: yes

  tasks:

    - name: Update APT cache
      ansible.builtin.apt:
        update_cache: yes

    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present
```

### What is cache_valid_time?

Suppose you run your playbook every 10 minutes.

You don't want Ansible to update the package cache every time.

You can use:

```yaml
- name: Update APT cache if older than one hour
  ansible.builtin.apt:
    update_cache: yes
    cache_valid_time: 3600
```

Here:

```text
3600 seconds = 1 hour
```

Other examples:

| Value | Time |
|---|---|
| `300` | 5 minutes |
| `600` | 10 minutes |
| `1800` | 30 minutes |
| `3600` | 1 hour |
| `86400` | 24 hours |

Ad-hoc:

```bash
ansible all -i inventory.ini -m apt -a "update_cache=yes cache_valid_time=3600" -b
```

---

# 6. Install Multiple Packages in a Single Task

This is extremely useful in real-time DevOps projects.

Suppose your manager asks you to install:

- Nginx
- Git
- Docker
- Curl
- Wget
- Vim
- Unzip

Instead of writing seven separate tasks, you can install all packages in one task.

### A. Ad-hoc

```bash
ansible all -i inventory.ini -m apt -a "name=nginx,git,curl,wget,vim,unzip state=present" -b
```

### B. Playbook

```yaml
---
- name: Install Multiple Packages
  hosts: all
  become: yes

  tasks:

    - name: Install DevOps packages
      ansible.builtin.apt:
        name:
          - nginx
          - git
          - curl
          - wget
          - vim
          - unzip
        state: present
        update_cache: yes
```

**Best practice:** Use a YAML list when installing multiple packages in playbooks.

---

# 7. Install a Specific Package Version

Suppose you want to install a particular Nginx version instead of the latest version.

First, check available versions:

```bash
apt-cache policy nginx
```

Example output:

```text
nginx:
  Installed: (none)
  Candidate: 1.24.0-2ubuntu7
  Version table:
     1.24.0-2ubuntu7 500
```

### A. Ad-hoc

```bash
ansible all -i inventory.ini -m apt -a "name=nginx=1.24.0-2ubuntu7 state=present" -b
```

### B. Playbook

```yaml
---
- name: Install Specific Nginx Version
  hosts: all
  become: yes

  tasks:

    - name: Install specific nginx version
      ansible.builtin.apt:
        name: nginx=1.24.0-2ubuntu7
        state: present
```

**Important:** The package version must be available in your configured APT repositories.

Package version availability depends on your Ubuntu release and repository configuration.

---

# 8. Upgrade Packages

There are two different things:

1. Updating repository information.
2. Upgrading installed packages.

These are not the same.

### A. Update repository information

Linux:

```bash
sudo apt update
```

Ansible:

```yaml
- name: Update repositories
  ansible.builtin.apt:
    update_cache: yes
```

### B. Upgrade installed packages

Linux:

```bash
sudo apt upgrade
```

Ansible:

```yaml
---
- name: Upgrade Packages
  hosts: all
  become: yes

  tasks:

    - name: Upgrade installed packages
      ansible.builtin.apt:
        upgrade: yes
        update_cache: yes
```

### Understanding upgrade options

| Value | Meaning |
|---|---|
| `no` | No upgrade |
| `yes` | Equivalent to safe upgrade |
| `safe` | Safe upgrade |
| `full` | Full upgrade |
| `dist` | Distribution upgrade |

Example:

```yaml
- name: Perform full upgrade
  ansible.builtin.apt:
    upgrade: full
    update_cache: yes
```

**Production warning:** Full upgrades can install and remove packages. They can also affect running services. Always test upgrades and plan maintenance windows.

---

# 9. Understanding autoremove

Suppose you install an application.

APT automatically installs additional dependencies.

Later, you uninstall the application.

Some dependencies may no longer be required.

You can remove these unnecessary packages using autoremove.

Linux:

```bash
sudo apt autoremove
```

### A. Ad-hoc

```bash
ansible all -i inventory.ini -m apt -a "autoremove=yes" -b
```

### B. Playbook

```yaml
---
- name: Remove Unused Dependencies
  hosts: all
  become: yes

  tasks:

    - name: Remove unnecessary packages
      ansible.builtin.apt:
        autoremove: yes
```

### Autoremove with purge

```yaml
- name: Remove unused packages and their configuration
  ansible.builtin.apt:
    autoremove: yes
    purge: yes
```

Be careful with autoremove on production systems. Review which packages APT plans to remove before running it.

---

# 10. Understanding clean and autoclean

These parameters manage the local APT package cache.

### clean

Removes downloaded package files from the local cache.

Linux:

```bash
sudo apt clean
```

Ad-hoc:

```bash
ansible all -i inventory.ini -m apt -a "clean=yes" -b
```

Playbook:

```yaml
- name: Clean APT cache
  ansible.builtin.apt:
    clean: yes
```

### autoclean

Removes downloaded package files that can no longer be downloaded from the repositories.

Linux:

```bash
sudo apt autoclean
```

Ad-hoc:

```bash
ansible all -i inventory.ini -m apt -a "autoclean=yes" -b
```

Playbook:

```yaml
- name: Autoclean APT cache
  ansible.builtin.apt:
    autoclean: yes
```

### Difference

| clean | autoclean |
|---|---|
| Removes all downloaded package files from the cache | Removes obsolete package files |
| Frees more cache space | More selective cleanup |

---

# 11. Install a Local .deb Package

Sometimes you download software directly from a vendor instead of installing it from the Ubuntu repository.

Examples:

- Google Chrome
- Jenkins
- Visual Studio Code
- Other third-party applications

Suppose you downloaded:

```text
/tmp/package.deb
```

You can install it using the APT module's `deb` parameter.

### Linux command

```bash
sudo apt install /tmp/package.deb
```

### A. Ad-hoc

```bash
ansible all -i inventory.ini -m apt -a "deb=/tmp/package.deb state=present" -b
```

### B. Playbook

```yaml
---
- name: Install Local DEB Package
  hosts: all
  become: yes

  tasks:

    - name: Install package
      ansible.builtin.apt:
        deb: /tmp/package.deb
        state: present
```

**Important:** The `.deb` file must already exist on the managed remote server.

If it is on your Ansible controller, use the `copy` module first or download it on the remote host.

### Complete example: Download and install a package

```yaml
---
- name: Download and Install Package
  hosts: all
  become: yes

  tasks:

    - name: Download package
      ansible.builtin.get_url:
        url: https://example.com/package.deb
        dest: /tmp/package.deb
        mode: '0644'

    - name: Install package
      ansible.builtin.apt:
        deb: /tmp/package.deb
        state: present
```

The URL above is a placeholder. Replace it with the actual vendor download URL.

---

# 12. Understanding install_recommends

When you install a package, APT may install recommended packages along with it.

Example:

```bash
sudo apt install nginx
```

You can control whether recommended packages should be installed.

### Ad-hoc

```bash
ansible all -i inventory.ini -m apt -a "name=nginx state=present install_recommends=no" -b
```

### Playbook

```yaml
---
- name: Install Nginx Without Recommended Packages
  hosts: all
  become: yes

  tasks:

    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        install_recommends: no
```

This can help minimize unnecessary packages on production servers.

---

# 13. Understanding only_upgrade

Suppose you want to upgrade Nginx only if it is already installed.

You don't want Ansible to install it if it is missing.

That's where `only_upgrade` is useful.

### Ad-hoc

```bash
ansible all -i inventory.ini -m apt -a "name=nginx state=latest only_upgrade=yes" -b
```

### Playbook

```yaml
---
- name: Upgrade Existing Nginx
  hosts: all
  become: yes

  tasks:

    - name: Upgrade nginx if already installed
      ansible.builtin.apt:
        name: nginx
        state: latest
        only_upgrade: yes
        update_cache: yes
```

This is useful when you want to upgrade an existing application without installing it on servers where it is absent.

---

# 14. Understanding lock_timeout

Sometimes multiple package-management processes run simultaneously.

For example:

- Ubuntu unattended upgrades.
- Another Ansible playbook.
- A manually running APT command.

You might encounter:

```text
Could not get lock /var/lib/dpkg/lock-frontend
```

The `lock_timeout` parameter tells Ansible how long to wait for the package manager lock.

### Ad-hoc

```bash
ansible all -i inventory.ini -m apt -a "name=nginx state=present lock_timeout=300" -b
```

### Playbook

```yaml
---
- name: Install Nginx
  hosts: all
  become: yes

  tasks:

    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        lock_timeout: 300
```

Here:

```text
300 seconds = 5 minutes
```

This is useful in automated deployment pipelines.

**Important:** `lock_timeout` makes Ansible wait for the lock. It does not resolve a permanently stuck package-management process.

---

# 15. Understanding dpkg_options

APT uses the lower-level Debian package manager called `dpkg`.

Sometimes you need to control how configuration files are handled during package installation.

One example is:

```yaml
dpkg_options: force-confdef,force-confold
```

Meaning:

- `force-confdef`: Use the default action for configuration files when possible.
- `force-confold`: Keep the currently installed configuration file when a package upgrade offers a modified version.

### Playbook

```yaml
---
- name: Install Nginx
  hosts: all
  become: yes

  tasks:

    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        dpkg_options: force-confdef,force-confold
```

This can be useful when maintaining customized configuration files during automated upgrades.

However, keeping an old configuration can mean missing new settings required by a newer package version. Review configuration changes before using this in production.

---

# 16. Understanding policy_rc_d

Sometimes you want to install a package without automatically starting its service.

For example, you want to install Nginx but don't want its service to start during installation.

The APT module supports `policy_rc_d`.

Example:

```yaml
---
- name: Install Nginx Without Starting Service
  hosts: all
  become: yes

  tasks:

    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        policy_rc_d: 101
```

The value `101` tells Debian's package service-start policy to deny automatic service startup during the package installation.

After installation, you can start Nginx explicitly using the Ansible service module.

```yaml
- name: Start nginx
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: yes
```

This is useful when you want precise control over application startup during deployments.

---

# 17. Real-Time DevOps Scenario: Install a Complete Web Server Environment

Let's imagine your manager gives you this task:

You have three Ubuntu EC2 instances.

You need to install the following packages:

1. Nginx
2. Git
3. Docker
4. Curl
5. Wget
6. Unzip
7. Vim
8. Java

You must also:

- Update APT repositories.
- Install all packages.
- Upgrade Nginx if already installed.
- Remove unnecessary dependencies.
- Clean the APT cache.

Let's automate it.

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

Create `webserver-setup.yml`.

```yaml
---
- name: Configure Web Server Environment
  hosts: webservers
  become: yes

  tasks:

    - name: Update APT repositories
      ansible.builtin.apt:
        update_cache: yes
        cache_valid_time: 3600

    - name: Install required packages
      ansible.builtin.apt:
        name:
          - nginx
          - git
          - curl
          - wget
          - unzip
          - vim
          - docker.io
          - openjdk-21-jdk
        state: present

    - name: Upgrade nginx
      ansible.builtin.apt:
        name: nginx
        state: latest
        update_cache: yes

    - name: Remove unnecessary dependencies
      ansible.builtin.apt:
        autoremove: yes

    - name: Clean APT cache
      ansible.builtin.apt:
        clean: yes
```

Execute:

```bash
ansible-playbook -i inventory.ini webserver-setup.yml
```

**Note:** Package availability depends on the Ubuntu version and enabled repositories. For example, `openjdk-21-jdk` must be available in the configured repositories.

### Verify packages on remote servers

```bash
ansible webservers -i inventory.ini -m command -a "nginx -v"
```

```bash
ansible webservers -i inventory.ini -m command -a "git --version"
```

```bash
ansible webservers -i inventory.ini -m command -a "java -version"
```

```bash
ansible webservers -i inventory.ini -m command -a "docker --version"
```

---

# 18. Real-Time Scenario: Install and Configure Nginx

This is an important practical exercise.

Imagine you have to configure Nginx on 10 Ubuntu servers.

Requirements:

1. Update APT repositories.
2. Install Nginx.
3. Start Nginx.
4. Enable Nginx at boot.
5. Verify the service.

For this, we combine three Ansible modules:

- `apt`
- `service`
- `command`

### Playbook

Create `nginx-setup.yml`.

```yaml
---
- name: Install and Configure Nginx
  hosts: webservers
  become: yes

  tasks:

    - name: Update APT cache
      ansible.builtin.apt:
        update_cache: yes
        cache_valid_time: 3600

    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present

    - name: Start and enable Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: yes

    - name: Check Nginx version
      ansible.builtin.command:
        cmd: nginx -v
      register: nginx_version
      changed_when: false

    - name: Display Nginx version
      ansible.builtin.debug:
        msg: "{{ nginx_version.stderr }}"
```

Execute:

```bash
ansible-playbook -i inventory.ini nginx-setup.yml
```

Why use `register`?

It stores the output of a task in a variable.

Why use `debug`?

It displays the stored output.

Why use `changed_when: false`?

Because checking the Nginx version does not actually change the server.

---

# 19. APT Module vs YUM Module vs DNF Module

This is an important interview question.

Different Linux distributions use different package managers.

| Distribution | Package manager | Ansible module |
|---|---|---|
| Ubuntu | APT | `ansible.builtin.apt` |
| Debian | APT | `ansible.builtin.apt` |
| Amazon Linux 2 | YUM | `ansible.builtin.yum` |
| Amazon Linux 2023 | DNF | `ansible.builtin.dnf` |
| RHEL 8/9 | DNF | `ansible.builtin.dnf` |
| CentOS 8/Stream | DNF | `ansible.builtin.dnf` |
| Rocky Linux | DNF | `ansible.builtin.dnf` |

### Example: Ubuntu

```yaml
- name: Install Nginx on Ubuntu
  ansible.builtin.apt:
    name: nginx
    state: present
```

### Example: Amazon Linux 2023

```yaml
- name: Install Nginx on Amazon Linux 2023
  ansible.builtin.dnf:
    name: nginx
    state: present
```

**Real-world tip:** If you manage Ubuntu and Amazon Linux servers together, use Ansible facts and conditional tasks to select the appropriate package manager.

---

# 20. Important APT Ad-hoc Commands Cheat Sheet

Assume your inventory file is `inventory.ini`.

| Operation | Command |
|---|---|
| Install Nginx | `ansible all -i inventory.ini -m apt -a "name=nginx state=present" -b` |
| Install latest Nginx | `ansible all -i inventory.ini -m apt -a "name=nginx state=latest" -b` |
| Remove Nginx | `ansible all -i inventory.ini -m apt -a "name=nginx state=absent" -b` |
| Purge Nginx | `ansible all -i inventory.ini -m apt -a "name=nginx state=absent purge=yes" -b` |
| Update repositories | `ansible all -i inventory.ini -m apt -a "update_cache=yes" -b` |
| Upgrade packages | `ansible all -i inventory.ini -m apt -a "upgrade=yes update_cache=yes" -b` |
| Full upgrade | `ansible all -i inventory.ini -m apt -a "upgrade=full update_cache=yes" -b` |
| Install multiple packages | `ansible all -i inventory.ini -m apt -a "name=nginx,git,curl,wget state=present" -b` |
| Autoremove | `ansible all -i inventory.ini -m apt -a "autoremove=yes" -b` |
| Clean cache | `ansible all -i inventory.ini -m apt -a "clean=yes" -b` |
| Autoclean | `ansible all -i inventory.ini -m apt -a "autoclean=yes" -b` |
| Install specific version | `ansible all -i inventory.ini -m apt -a "name=nginx=1.24.0-2ubuntu7 state=present" -b` |
| Hold package | `ansible all -i inventory.ini -m apt -a "name=nginx state=held" -b` |

---

# 21. Important Interview Questions and Answers

### Q1. What is the Ansible APT module?

The APT module is used to manage software packages on Debian-based Linux distributions, such as Ubuntu and Debian.

### Q2. What is the difference between present and latest?

`present` ensures that the package is installed, whereas `latest` ensures that the package is upgraded to the latest available version.

### Q3. What is update_cache?

It updates the local APT repository information, similar to running `apt update`.

### Q4. Does update_cache upgrade installed packages?

No. It only downloads updated package information.

### Q5. How do you install multiple packages?

```yaml
- name: Install packages
  ansible.builtin.apt:
    name:
      - nginx
      - git
      - curl
    state: present
```

### Q6. What is the difference between remove and purge?

Remove uninstalls the package but normally retains package-managed configuration files. Purge also removes those configuration files.

### Q7. What is autoremove?

It removes packages that were automatically installed as dependencies and are no longer required.

### Q8. What is the difference between clean and autoclean?

Clean removes downloaded package files from the local cache, while autoclean removes obsolete package files.

### Q9. How do you install a specific package version?

```yaml
- name: Install specific version
  ansible.builtin.apt:
    name: nginx=1.24.0-2ubuntu7
    state: present
```

### Q10. What is cache_valid_time?

It specifies how old the APT cache can be before Ansible refreshes it.

### Q11. What is lock_timeout?

It specifies how long Ansible waits for the APT package manager lock.

### Q12. What is only_upgrade?

It ensures that a package is upgraded only if it is already installed.

### Q13. Can we use the APT module on Amazon Linux?

No. Amazon Linux uses YUM or DNF. Use the appropriate Ansible package-management module.

### Q14. What is the purpose of become: yes?

It enables privilege escalation using sudo, which is generally required for package installation and removal.

### Q15. What is idempotency in the APT module?

It means Ansible checks the current package state and only installs, removes or upgrades packages when necessary to achieve the desired state.

---

# 22. Practice Exercises – Try Yourself

Use your existing Ansible controller and EC2 managed Ubuntu instances.

### Level 1 – Beginner

1. Install Nginx.
2. Install Git.
3. Install Curl.
4. Install Wget.
5. Install Vim.
6. Remove Vim.
7. Update APT repositories.

### Level 2 – Intermediate

1. Install Nginx, Git, Java and Docker together using one task.
2. Upgrade Nginx to the latest version.
3. Install a specific version of Nginx.
4. Remove Nginx and its configuration files.
5. Clean the APT cache.
6. Remove unnecessary dependencies.
7. Hold the Nginx package.
8. Unhold the Nginx package.

### Level 3 – Advanced

Create a playbook that:

1. Updates APT repositories.
2. Installs Nginx, Git, Docker and Java.
3. Installs the latest available Nginx version.
4. Configures package installation to retain existing configuration files.
5. Sets an APT lock timeout of 300 seconds.
6. Removes unnecessary dependencies.
7. Cleans the APT cache.
8. Displays installed package versions.

Try completing all exercises using both Ad-hoc commands and Playbooks.

---

# 23. Most Important APT Commands to Remember

If you remember these commands, you can perform most everyday package-management operations.

```bash
# 1. Update repositories
ansible all -m apt -a "update_cache=yes" -b

# 2. Install package
ansible all -m apt -a "name=nginx state=present" -b

# 3. Install latest package
ansible all -m apt -a "name=nginx state=latest" -b

# 4. Remove package
ansible all -m apt -a "name=nginx state=absent" -b

# 5. Upgrade all packages
ansible all -m apt -a "upgrade=yes update_cache=yes" -b

# 6. Install multiple packages
ansible all -m apt -a "name=nginx,git,curl,wget state=present" -b

# 7. Remove unnecessary dependencies
ansible all -m apt -a "autoremove=yes" -b

# 8. Clean package cache
ansible all -m apt -a "clean=yes" -b
```

---

## 24. What Should You Learn Next?

Now that you understand the APT module, I recommend learning these modules in this order:

| Order | Module | Why it is important |
|---|---|---|
| 1 | File | Manage files, directories and permissions |
| 2 | APT | Install and manage packages |
| 3 | Service | Start, stop, restart and enable services |
| 4 | Copy | Copy files from controller to managed nodes |
| 5 | Template | Generate dynamic configuration files |
| 6 | User | Create and manage Linux users |
| 7 | Group | Manage Linux groups |
| 8 | Command | Execute commands on remote servers |
| 9 | Shell | Execute shell commands |
| 10 | Stat | Check file and directory information |
| 11 | Get_url | Download files from the internet |
| 12 | Git | Clone and manage Git repositories |

**My recommendation:** Your next module should be the **Ansible Service Module**.

Why?

Because in real-time DevOps projects, you frequently combine:

```text
APT MODULE
    |
    |-- Install Nginx
    |
FILE MODULE
    |
    |-- Create application directories
    |
COPY / TEMPLATE MODULE
    |
    |-- Deploy configuration files
    |
SERVICE MODULE
    |
    |-- Start Nginx
    |-- Enable Nginx
    |-- Restart Nginx
```

This is the foundation of automating Linux server provisioning and application deployments using Ansible.
