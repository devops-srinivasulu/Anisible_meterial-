# Ansible Docker Container Module – Complete Guide (Beginner to Advanced)

The Ansible **Docker Container module** is used to create, start, stop, restart, remove, and manage Docker containers on remote servers.

In simple words:

Suppose you have 5 EC2 instances and want to deploy an Nginx container on all 5 servers.

Instead of manually running Docker commands on every server, you can use Ansible to automate the entire process.

**Module name:** `community.docker.docker_container`

**Important:** Unlike modules such as `file`, `apt`, and `systemd`, Docker modules are part of the `community.docker` collection, not the built-in Ansible collection.

Official documentation: [Docker Container Module – Ansible Documentation](https://docs.ansible.com/ansible/latest/collections/community/docker/docker_container_module.html?utm_source=chatgpt.com)

---

# 1. Understanding the Docker Container Module

First, understand the relationship between Docker commands and Ansible modules.

| Docker command | Ansible equivalent |
|---|---|
| `docker run` | `docker_container` with `state: started` |
| `docker start` | `docker_container` with `state: started` |
| `docker stop` | `docker_container` with `state: stopped` |
| `docker restart` | `docker_container` with `state: started` and `restart: true` |
| `docker rm` | `docker_container` with `state: absent` |
| `docker pull` | `docker_image` with `source: pull` |
| `docker ps` | `docker_host_info` or `command` |
| `docker logs` | `docker_container_info` or `command` |

For example, the normal Docker command:

```bash
docker run -d --name mynginx -p 8080:80 nginx
```

Equivalent Ansible playbook:

```yaml
---
- name: Run Nginx container
  hosts: all
  become: yes

  tasks:
    - name: Create and start Nginx container
      community.docker.docker_container:
        name: mynginx
        image: nginx:latest
        state: started
        ports:
          - "8080:80"
```

---

# 2. Install Docker Collection

Before using the Docker Container module, install the required collection on your Ansible controller.

Execute:

```bash
ansible-galaxy collection install community.docker
```

Verify installation:

```bash
ansible-galaxy collection list
```

You should see:

```text
community.docker
```

### Install Docker SDK for Python

The Docker modules generally require Docker SDK for Python on the machine where the Docker API is accessed.

If Ansible connects to a remote EC2 instance and manages its local Docker daemon, install the SDK on that remote EC2 instance.

For Ubuntu:

```bash
sudo apt update
sudo apt install python3-pip -y
sudo pip3 install docker
```

On modern Ubuntu systems, installing Python packages globally with pip may be blocked by externally managed environment protection. In that case, use an appropriate virtual environment or your distribution's Python Docker SDK package.

For example:

```bash
sudo apt install python3-docker -y
```

Also ensure Docker Engine is installed and running on the target server.

Check:

```bash
docker --version
sudo systemctl status docker
```

---

# 3. Basic Syntax

```yaml
---
- name: Docker container example
  hosts: all
  become: yes

  tasks:
    - name: Create Docker container
      community.docker.docker_container:
        name: mycontainer
        image: nginx:latest
        state: started
```

### Explanation

| Parameter | Explanation |
|---|---|
| `name` | Container name |
| `image` | Docker image |
| `state` | Desired container state |
| `ports` | Port mapping |
| `env` | Environment variables |
| `volumes` | Volume mounts |
| `networks` | Docker networks |
| `restart_policy` | Container restart policy |
| `command` | Container startup command |
| `entrypoint` | Override container entrypoint |
| `pull` | Control image pulling |
| `recreate` | Recreate an existing container |
| `restart` | Restart an existing container |
| `published_ports` | Alternative port mapping parameter in supported versions |

---

# 4. Ad-hoc Commands

Ad-hoc commands allow you to execute a single Ansible task without writing a YAML playbook.

**Important:** Ansible ad-hoc commands can be difficult to format when passing lists and complex values. For learning, start with simple examples.

### Example 1: Create and start Nginx container

```bash
ansible all -i inventory.ini -b -m community.docker.docker_container -a "name=mynginx image=nginx state=started"
```

Explanation:

- `all` – Execute against all inventory hosts.
- `-i inventory.ini` – Inventory file.
- `-b` – Become root.
- `-m` – Specify module.
- `name=mynginx` – Container name.
- `image=nginx` – Docker image.
- `state=started` – Ensure container is running.

### Example 2: Stop a container

```bash
ansible all -i inventory.ini -b -m community.docker.docker_container -a "name=mynginx state=stopped"
```

### Example 3: Remove a container

```bash
ansible all -i inventory.ini -b -m community.docker.docker_container -a "name=mynginx state=absent"
```

### Example 4: Restart a container

```bash
ansible all -i inventory.ini -b -m community.docker.docker_container -a "name=mynginx state=started restart=true"
```

### Example 5: Create Nginx with port mapping

```bash
ansible all -i inventory.ini -b -m community.docker.docker_container -a 'name=mynginx image=nginx state=started ports=["8080:80"]'
```

Now access:

```text
http://EC2-PUBLIC-IP:8080
```

Make sure the EC2 security group permits inbound TCP traffic on port 8080.

---

# 5. Playbook Examples

Let's understand each operation with practical examples.

## Example 1: Create an Nginx container

Create a playbook:

```bash
vi nginx.yml
```

Add:

```yaml
---
- name: Deploy Nginx using Docker
  hosts: all
  become: yes

  tasks:

    - name: Create Nginx container
      community.docker.docker_container:
        name: mynginx
        image: nginx:latest
        state: started
        ports:
          - "8080:80"
```

Execute:

```bash
ansible-playbook -i inventory.ini nginx.yml
```

Verify:

```bash
docker ps
```

Expected output will show a running Nginx container with port mapping similar to:

```text
0.0.0.0:8080->80/tcp
```

Test:

```bash
curl http://localhost:8080
```

---

## Example 2: Stop a container

```yaml
---
- name: Stop Docker container
  hosts: all
  become: yes

  tasks:

    - name: Stop Nginx container
      community.docker.docker_container:
        name: mynginx
        state: stopped
```

**What happens?**

Ansible stops the container but does not delete it.

Verify:

```bash
docker ps -a
```

---

## Example 3: Remove a container

```yaml
---
- name: Remove Docker container
  hosts: all
  become: yes

  tasks:

    - name: Remove Nginx container
      community.docker.docker_container:
        name: mynginx
        state: absent
```

This removes the container.

**Remember:**

`state: absent` removes the container, not necessarily its Docker image or named volumes.

---

## Example 4: Run a container with port mapping

Suppose you want to run an Nginx container on port 8080.

```yaml
---
- name: Nginx port mapping
  hosts: all
  become: yes

  tasks:

    - name: Run Nginx container
      community.docker.docker_container:
        name: nginx-server
        image: nginx:latest
        state: started

        ports:
          - "8080:80"
```

Understanding:

```text
8080:80
```

- 8080 = Host port.
- 80 = Container port.

Traffic flow:

```text
Browser
   |
   | http://EC2-PUBLIC-IP:8080
   |
EC2 Server
   |
   | Port 8080
   |
Docker Container
   |
   | Port 80
   |
Nginx
```

---

# 6. Environment Variables

This is very important for real-world DevOps deployments.

Suppose you have a Java application that requires:

```text
SPRING_DATASOURCE_URL
SPRING_DATASOURCE_USERNAME
SPRING_DATASOURCE_PASSWORD
```

You can pass environment variables using `env`.

Example:

```yaml
---
- name: Run Java application
  hosts: all
  become: yes

  tasks:

    - name: Start application container
      community.docker.docker_container:
        name: java-app
        image: myapp:v1
        state: started

        ports:
          - "8080:8080"

        env:
          SPRING_DATASOURCE_URL: "jdbc:postgresql://database:5432/mydb"
          SPRING_DATASOURCE_USERNAME: "admin"
          SPRING_DATASOURCE_PASSWORD: "mypassword"
```

**Security recommendation:** Never store actual production database passwords in GitHub playbooks. Use Ansible Vault or a secrets manager.

For example, create an encrypted variables file:

```bash
ansible-vault create secrets.yml
```

Add:

```yaml
db_username: admin
db_password: StrongPassword123
```

Then use:

```yaml
env:
  SPRING_DATASOURCE_USERNAME: "{{ db_username }}"
  SPRING_DATASOURCE_PASSWORD: "{{ db_password }}"
```

Execute:

```bash
ansible-playbook -i inventory.ini java-app.yml --ask-vault-pass
```

---

# 7. Volume Mapping

Docker volumes allow containers to store persistent data outside their writable container layer.

Suppose you want to mount a directory from the EC2 host into an Nginx container.

Docker command:

```bash
docker run -d \
  --name nginx \
  -p 8080:80 \
  -v /opt/website:/usr/share/nginx/html \
  nginx
```

Ansible equivalent:

```yaml
---
- name: Run Nginx with volume
  hosts: all
  become: yes

  tasks:

    - name: Create website directory
      ansible.builtin.file:
        path: /opt/website
        state: directory
        mode: '0755'

    - name: Start Nginx container
      community.docker.docker_container:
        name: nginx-server
        image: nginx:latest
        state: started

        ports:
          - "8080:80"

        volumes:
          - /opt/website:/usr/share/nginx/html
```

Now files placed inside:

```text
/opt/website
```

will be available to Nginx at:

```text
/usr/share/nginx/html
```

inside the container.

---

# 8. Restart Policy

Suppose your EC2 instance restarts.

You want Docker to automatically restart the Nginx container.

Use:

```yaml
---
- name: Container restart policy
  hosts: all
  become: yes

  tasks:

    - name: Run Nginx container
      community.docker.docker_container:
        name: nginx-server
        image: nginx:latest
        state: started

        restart_policy: always

        ports:
          - "8080:80"
```

### Common restart policies

| Policy | Meaning |
|---|---|
| `no` | Never automatically restart |
| `always` | Always restart |
| `unless-stopped` | Restart unless manually stopped |
| `on-failure` | Restart when container exits unsuccessfully |

Note that Docker restart policies take effect when the Docker daemon starts and the container is configured with the policy.

---

# 9. Pull a Docker Image

The `docker_container` module can pull an image when required.

However, Ansible also provides a separate module specifically for image management:

`community.docker.docker_image`

Example:

```yaml
---
- name: Pull Docker image
  hosts: all
  become: yes

  tasks:

    - name: Download Nginx image
      community.docker.docker_image:
        name: nginx:latest
        source: pull
```

Equivalent Docker command:

```bash
docker pull nginx:latest
```

Official documentation: [Docker Image Module](https://docs.ansible.com/ansible/latest/collections/community/docker/docker_image_module.html?utm_source=chatgpt.com)

---

# 10. Execute Commands Inside Containers

Suppose you want to execute a command inside a running container.

You can use Ansible's `command` module with Docker exec.

Example:

```yaml
---
- name: Execute command inside container
  hosts: all
  become: yes

  tasks:

    - name: Check Nginx version
      ansible.builtin.command:
        cmd: docker exec mynginx nginx -v
      register: nginx_version
      changed_when: false

    - name: Display Nginx version
      ansible.builtin.debug:
        var: nginx_version.stderr
```

You can also use the `community.docker.docker_container_exec` module for this purpose.

Example:

```yaml
---
- name: Execute command inside container
  hosts: all
  become: yes

  tasks:

    - name: Execute command
      community.docker.docker_container_exec:
        container: mynginx
        command: nginx -v
      register: result

    - name: Display output
      ansible.builtin.debug:
        var: result
```

---

# 11. Register – Capture Container Information

Just like the URI module, you can use `register` to capture task output.

```yaml
---
- name: Docker register example
  hosts: all
  become: yes

  tasks:

    - name: Start Nginx container
      community.docker.docker_container:
        name: nginx-server
        image: nginx:latest
        state: started
      register: container_result

    - name: Display container information
      ansible.builtin.debug:
        var: container_result
```

This allows you to inspect information returned by the Docker module.

---

# 12. Advanced Example – Deploy a Container and Verify It

This is a common DevOps automation scenario.

Your requirement:

1. Pull the Nginx image.
2. Create a container.
3. Map port 8080 to 80.
4. Start the container.
5. Verify whether Nginx is accessible.

Complete playbook:

```yaml
---
- name: Deploy and verify Nginx
  hosts: all
  become: yes

  tasks:

    - name: Pull Nginx image
      community.docker.docker_image:
        name: nginx:latest
        source: pull

    - name: Create and start Nginx container
      community.docker.docker_container:
        name: nginx-server
        image: nginx:latest
        state: started

        ports:
          - "8080:80"

        restart_policy: always

    - name: Wait for Nginx to become accessible
      ansible.builtin.uri:
        url: http://localhost:8080
        method: GET
        status_code: 200
      register: nginx_health
      until: nginx_health.status == 200
      retries: 10
      delay: 5

    - name: Display deployment status
      ansible.builtin.debug:
        msg: "Nginx container deployed successfully!"
```

Run:

```bash
ansible-playbook -i inventory.ini nginx-deploy.yml
```

---

# 13. Important Docker Container Parameters

| Parameter | Purpose |
|---|---|
| `name` | Container name |
| `image` | Image name |
| `state` | Desired container state |
| `ports` | Host-to-container port mapping |
| `env` | Environment variables |
| `volumes` | Volume mapping |
| `restart_policy` | Restart policy |
| `networks` | Docker networks |
| `command` | Container command |
| `entrypoint` | Container entrypoint |
| `pull` | Image pulling behavior |
| `recreate` | Recreate the container |
| `restart` | Restart an existing container |
| `published_ports` | Published port configuration |
| `memory` | Memory limit |
| `cpus` | CPU limit |
| `user` | Container process user |
| `working_dir` | Container working directory |
| `detach` | Run container in the background |

---

# 14. Common Errors and Solutions

### Error 1: Docker SDK is not installed

Example:

```text
Failed to import the required Python library (Docker SDK for Python)
```

Solution:

Install the Docker Python SDK on the machine executing the Docker module.

For remote Docker management, this is generally the managed host.

```bash
sudo apt install python3-docker -y
```

### Error 2: Docker daemon is not running

Example:

```text
Cannot connect to the Docker daemon
```

Solution:

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

### Error 3: Permission denied

Example:

```text
Permission denied while trying to connect to the Docker daemon socket
```

Solution:

Use Ansible privilege escalation:

```yaml
become: yes
```

### Error 4: Port already allocated

Example:

```text
Bind for 0.0.0.0:8080 failed: port is already allocated
```

Solution:

Check which process is using the port:

```bash
sudo ss -tulpn | grep 8080
```

Choose another available host port or stop the conflicting service.

### Error 5: Image not found

Check whether the image exists:

```bash
docker images
```

Pull it:

```bash
docker pull nginx:latest
```

Also check the image name and tag.

---

# 15. Docker Container vs Docker Compose Module

Ansible provides separate modules for managing individual containers and Docker Compose applications.

| Feature | Docker Container | Docker Compose |
|---|---|---|
| Module | `docker_container` | `docker_compose_v2` |
| Purpose | Manage individual containers | Manage multi-container applications |
| Nginx | Yes | Yes |
| Spring Boot | Yes | Yes |
| PostgreSQL | Yes | Yes |
| Multiple services | Possible, but requires separate tasks | Designed for this |
| YAML configuration | Ansible playbook | Compose YAML + Ansible |

For example, suppose your application has:

```text
Frontend
Backend
PostgreSQL
Redis
Nginx
```

You can manage these individually using `docker_container`, or use Docker Compose through Ansible.

For a multi-container application, Docker Compose is generally easier to maintain.

---

# 16. Interview Questions and Answers

**Q1. What is the Docker Container module in Ansible?**

The Docker Container module is used to automate Docker container lifecycle operations such as creating, starting, stopping, restarting and removing containers on remote hosts.

**Q2. What is the difference between `docker_container` and `docker_image`?**

- `docker_container` manages Docker containers.
- `docker_image` manages Docker images, including pulling and removing images.

**Q3. What is the purpose of `state: started`?**

It ensures that the specified container exists and is running.

**Q4. What is the purpose of `state: absent`?**

It removes the specified container.

**Q5. What is a Docker restart policy?**

It determines whether Docker should automatically restart a container when it stops or when the Docker daemon restarts.

**Q6. What is volume mapping?**

Volume mapping connects a directory or volume on the host to a location inside a container. It is commonly used for persistent data and application files.

**Q7. Where should the Docker SDK be installed?**

On the machine where the Docker API is accessed. When managing Docker on a remote EC2 instance, install the SDK on that EC2 instance.

**Q8. Is `docker_container` an Ansible built-in module?**

No. It belongs to the `community.docker` collection.

---

# 17. Practical Tasks – Try These Yourself

Use your existing Ansible controller and EC2 inventory.

| Level | Task |
|---|---|
| Beginner | Create an Nginx container. |
| Beginner | Stop and start the container. |
| Beginner | Remove the container. |
| Intermediate | Run Nginx on host port 8080. |
| Intermediate | Mount `/opt/website` inside Nginx. |
| Intermediate | Configure restart policy. |
| Advanced | Deploy a Java application container. |
| Advanced | Pass database credentials through environment variables. |
| Advanced | Set CPU and memory limits. |
| Real-world | Deploy Nginx and verify its health using the URI module. |

## My recommendation: Learn these Docker Ansible modules next

Learn them in this order:

| Order | Module | Purpose |
|---|---|---|
| 1 | `docker_image` | Pull, build and manage images |
| 2 | `docker_container` | Create and manage containers |
| 3 | `docker_network` | Create and manage networks |
| 4 | `docker_volume` | Manage persistent volumes |
| 5 | `docker_container_exec` | Execute commands inside containers |
| 6 | `docker_compose_v2` | Deploy multi-container applications |

**Next practical goal:** Build an Ansible playbook that installs Docker on a fresh Ubuntu EC2 instance, pulls an Nginx image, starts a container on port 8080, and verifies the deployment using the URI module.
