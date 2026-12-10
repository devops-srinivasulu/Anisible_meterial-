# Ansible URI Module – Complete Guide (Beginner to Advanced)

The Ansible **URI module** is used to interact with web services and APIs using HTTP and HTTPS requests.

In simple words:

You can use the URI module to perform actions such as:
- Check whether a website is accessible.
- Call REST APIs.
- Send GET, POST, PUT, PATCH and DELETE requests.
- Create resources through APIs.
- Send JSON data to APIs.
- Download files from URLs.
- Verify application health after deployment.
- Check HTTP response codes.

**Module name:** `ansible.builtin.uri`

Unlike the `file`, `apt`, and `systemd` modules, which manage servers, the URI module communicates with web servers and APIs.

---

# 1. Understanding HTTP Methods

Before learning the module, understand these HTTP methods.

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve information | Get user details |
| POST | Create new information | Create a new user |
| PUT | Update existing information | Update user details |
| PATCH | Partially update information | Update user's email |
| DELETE | Delete information | Delete a user |
| HEAD | Retrieve response headers only | Check website headers |

For example, imagine your application is running at:

`https://example.com`

You want Ansible to check whether the website is working.

You can use the URI module with the GET method.

---

# 2. Basic Syntax

```yaml
- name: Task name
  ansible.builtin.uri:
    url: "https://example.com"
    method: GET
    status_code: 200
```

### Explanation

| Parameter | Explanation |
|---|---|
| `url` | API or website URL |
| `method` | HTTP method |
| `status_code` | Expected HTTP response code |
| `return_content` | Returns response body |
| `body` | Data sent to API |
| `body_format` | Format of request body |
| `headers` | HTTP request headers |
| `timeout` | Request timeout in seconds |
| `user` | Username for HTTP authentication |
| `password` | Password for HTTP authentication |
| `dest` | Destination path when downloading files |
| `creates` | Skip request if a specified file already exists |
| `removes` | Run request only if a specified file exists |

---

# 3. Ad-hoc Commands

Ad-hoc commands allow you to execute a single Ansible task without creating a playbook.

### Example 1: Check website availability

```bash
ansible all -i inventory.ini -m uri -a "url=https://google.com method=GET status_code=200"
```

Explanation:

- `all` – Execute against all inventory hosts.
- `-i inventory.ini` – Inventory file.
- `-m uri` – Use URI module.
- `url` – Website to check.
- `method=GET` – Send GET request.
- `status_code=200` – Expect HTTP 200.

### Example 2: Check an application running on port 8080

```bash
ansible all -i inventory.ini -m uri -a "url=http://localhost:8080 method=GET status_code=200"
```

**Important:** This request runs from each remote machine. Therefore, `localhost` means the remote machine, not your Ansible controller.

### Example 3: Check whether a website returns HTTP 200 or 301

```bash
ansible all -i inventory.ini -m uri -a "url=https://example.com method=GET status_code=200,301"
```

### Example 4: Get the website response content

```bash
ansible all -i inventory.ini -m uri -a "url=https://example.com method=GET return_content=yes"
```

### Example 5: Check API response

```bash
ansible all -i inventory.ini -m uri -a "url=https://jsonplaceholder.typicode.com/users/1 method=GET return_content=yes status_code=200"
```

---

# 4. Playbook Examples

## Example 1: Check website availability

Create a file:

```bash
vi check-website.yml
```

Add:

```yaml
---
- name: Check website availability
  hosts: all
  become: yes

  tasks:
    - name: Check Google website
      ansible.builtin.uri:
        url: https://google.com
        method: GET
        status_code: 200
      register: website_status

    - name: Display website status
      ansible.builtin.debug:
        msg: "Website is accessible. HTTP Status: {{ website_status.status }}"
```

Execute:

```bash
ansible-playbook -i inventory.ini check-website.yml
```

### What happens?

1. Ansible connects to each remote host.
2. The URI module sends an HTTP GET request.
3. It checks whether the response is HTTP 200.
4. The response is stored in `website_status`.
5. The debug module displays the HTTP status.

---

## Example 2: Check your application health endpoint

Imagine you deployed a Spring Boot application on an EC2 instance.

Your application runs on:

```text
http://localhost:8080
```

Your health endpoint is:

```text
http://localhost:8080/actuator/health
```

Playbook:

```yaml
---
- name: Check Spring Boot application health
  hosts: all

  tasks:
    - name: Check application health
      ansible.builtin.uri:
        url: http://localhost:8080/actuator/health
        method: GET
        status_code: 200
        return_content: yes
      register: app_health

    - name: Display application health
      ansible.builtin.debug:
        var: app_health.json
```

Example response:

```json
{
    "status": "UP"
}
```

**Why is this useful?**

After deploying your application, you can verify whether the application is actually responding instead of simply checking whether its systemd service is running.

---

# 5. Understanding register and Response Variables

One of the most important concepts in Ansible is `register`.

It stores the output of a task in a variable.

Example:

```yaml
---
- name: URI register example
  hosts: all

  tasks:
    - name: Get API response
      ansible.builtin.uri:
        url: https://jsonplaceholder.typicode.com/users/1
        method: GET
        return_content: yes
      register: api_result

    - name: Display status code
      ansible.builtin.debug:
        var: api_result.status

    - name: Display response body
      ansible.builtin.debug:
        var: api_result.content
```

Some important response attributes:

| Variable | Meaning |
|---|---|
| `api_result.status` | HTTP status code |
| `api_result.content` | Response body |
| `api_result.json` | Parsed JSON response |
| `api_result.url` | Requested URL |
| `api_result.elapsed` | Time taken for the request |

---

# 6. POST Method – Create a Resource Through an API

Suppose you want to create a new user using a REST API.

API endpoint:

```text
https://jsonplaceholder.typicode.com/posts
```

Playbook:

```yaml
---
- name: Create a post using REST API
  hosts: all

  tasks:
    - name: Create new post
      ansible.builtin.uri:
        url: https://jsonplaceholder.typicode.com/posts
        method: POST

        body_format: json

        body:
          title: "Ansible Learning"
          body: "Learning Ansible URI module"
          userId: 1

        status_code: 201
        return_content: yes

      register: post_result

    - name: Display API response
      ansible.builtin.debug:
        var: post_result.json
```

### Explanation

**`body_format: json`**

Specifies that the request body should be sent as JSON.

**`body`**

Contains the information you want to send.

The request body will look like:

```json
{
    "title": "Ansible Learning",
    "body": "Learning Ansible URI module",
    "userId": 1
}
```

**`status_code: 201`**

HTTP 201 means the server successfully created a resource.

Note: JSONPlaceholder is a testing API. It simulates creation and does not permanently save your post.

---

# 7. PUT Method – Update an Existing Resource

```yaml
---
- name: Update existing post
  hosts: all

  tasks:
    - name: Update post
      ansible.builtin.uri:
        url: https://jsonplaceholder.typicode.com/posts/1
        method: PUT

        body_format: json

        body:
          id: 1
          title: "Updated Ansible Post"
          body: "Learning Ansible PUT method"
          userId: 1

        status_code: 200
        return_content: yes

      register: update_result

    - name: Display updated information
      ansible.builtin.debug:
        var: update_result.json
```

PUT generally replaces the resource representation with the supplied data.

---

# 8. DELETE Method – Delete a Resource

```yaml
---
- name: Delete API resource
  hosts: all

  tasks:
    - name: Delete post
      ansible.builtin.uri:
        url: https://jsonplaceholder.typicode.com/posts/1
        method: DELETE
        status_code: 200,204
```

HTTP 200 or 204 can indicate a successful deletion, depending on the API.

---

# 9. Headers – Send Authentication Tokens

In production environments, APIs often require authentication.

For example:

```text
Authorization: Bearer YOUR_TOKEN
```

Playbook:

```yaml
---
- name: API authentication example
  hosts: all

  vars:
    api_token: "YOUR_API_TOKEN"

  tasks:
    - name: Call authenticated API
      ansible.builtin.uri:
        url: https://api.example.com/users
        method: GET

        headers:
          Authorization: "Bearer {{ api_token }}"
          Accept: "application/json"

        status_code: 200
        return_content: yes

      register: api_response
```

**Production recommendation:** Do not hardcode API tokens in playbooks or commit them to GitHub. Store them using Ansible Vault or another approved secrets manager.

---

# 10. Basic Authentication

Some APIs use username and password authentication.

```yaml
---
- name: Basic authentication example
  hosts: all

  tasks:
    - name: Access protected API
      ansible.builtin.uri:
        url: https://example.com/api/users
        method: GET

        url_username: admin
        url_password: "YOUR_PASSWORD"

        force_basic_auth: yes

        status_code: 200
```

Use HTTPS for basic authentication so credentials are encrypted in transit.

---

# 11. Download Files Using URI

You can download files from a URL using `dest`.

```yaml
---
- name: Download file using URI
  hosts: all

  tasks:
    - name: Download application file
      ansible.builtin.uri:
        url: https://example.com/application.tar.gz
        method: GET
        dest: /tmp/application.tar.gz
        status_code: 200
```

After execution, the file will be available at:

```bash
/tmp/application.tar.gz
```

**Note:** For straightforward file downloads, `ansible.builtin.get_url` is usually the better choice. URI is particularly useful when downloads require API authentication or custom HTTP headers.

---

# 12. Advanced Example – Retry Until Application Is Available

This is one of the most useful real-world DevOps scenarios.

Imagine:
- You deploy a Spring Boot application.
- The systemd service starts.
- However, Java takes 30 seconds to initialize.
- You need Ansible to wait until the application is healthy.

Use `until`, `retries`, and `delay`.

```yaml
---
- name: Wait until application becomes healthy
  hosts: all

  tasks:
    - name: Check application health
      ansible.builtin.uri:
        url: http://localhost:8080/actuator/health
        method: GET
        status_code: 200
      register: health_check

      until: health_check.status == 200
      retries: 10
      delay: 5

    - name: Display application status
      ansible.builtin.debug:
        msg: "Application is healthy!"
```

### Understanding the retry parameters

| Parameter | Meaning |
|---|---|
| `register` | Stores the task result |
| `until` | Condition that must become true |
| `retries` | Maximum number of attempts |
| `delay` | Seconds between attempts |

In this example, Ansible retries the health check up to 10 times, waiting 5 seconds between attempts.

---

# 13. Real-World DevOps Example – Deploy and Verify Application

This example combines the modules you have learned:

- `apt`
- `file`
- `copy`
- `systemd`
- `uri`

```yaml
---
- name: Deploy and verify Spring Boot application
  hosts: all
  become: yes

  tasks:

    - name: Install Java
      ansible.builtin.apt:
        name: openjdk-21-jdk
        state: present
        update_cache: yes

    - name: Create application directory
      ansible.builtin.file:
        path: /opt/myapp
        state: directory
        mode: '0755'

    - name: Copy application JAR
      ansible.builtin.copy:
        src: ./app.jar
        dest: /opt/myapp/app.jar
        mode: '0644'

    - name: Create systemd service
      ansible.builtin.copy:
        dest: /etc/systemd/system/myapp.service
        content: |
          [Unit]
          Description=Spring Boot Application
          After=network.target

          [Service]
          User=root
          WorkingDirectory=/opt/myapp
          ExecStart=/usr/bin/java -jar /opt/myapp/app.jar
          Restart=always

          [Install]
          WantedBy=multi-user.target

    - name: Start application
      ansible.builtin.systemd:
        name: myapp
        state: started
        enabled: yes
        daemon_reload: yes

    - name: Wait until application is healthy
      ansible.builtin.uri:
        url: http://localhost:8080/actuator/health
        method: GET
        status_code: 200
      register: health
      until: health.status == 200
      retries: 12
      delay: 5

    - name: Display deployment status
      ansible.builtin.debug:
        msg: "Deployment successful. Application is healthy!"
```

**Important:** This is a learning example. In production, configure a dedicated non-root application user, correct file ownership, secure secrets, and a proper health endpoint. Also, the local `app.jar` must exist on the controller relative to the playbook.

---

# 14. Important URI Module Parameters – Quick Reference

| Parameter | Purpose |
|---|---|
| `url` | API or website URL |
| `method` | GET, POST, PUT, PATCH, DELETE |
| `status_code` | Expected HTTP status |
| `body` | Request data |
| `body_format` | JSON, form-urlencoded, raw |
| `headers` | HTTP headers |
| `return_content` | Return response body |
| `timeout` | Request timeout |
| `dest` | Download destination |
| `url_username` | Authentication username |
| `url_password` | Authentication password |
| `force_basic_auth` | Send basic authentication immediately |
| `validate_certs` | Verify HTTPS certificates |
| `follow_redirects` | Handle HTTP redirects |
| `creates` | Skip if a file exists |
| `removes` | Run only if a file exists |
| `status_code` | Acceptable response status codes |

---

# 15. Common HTTP Status Codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 202 | Accepted |
| 204 | No Content |
| 301 | Permanent Redirect |
| 302 | Temporary Redirect |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

These codes are especially important when troubleshooting applications behind Nginx, ALB, or Kubernetes Ingress.

---

# 16. Common Interview Questions

**Q1. What is the Ansible URI module?**

The URI module is used to communicate with web servers and REST APIs through HTTP and HTTPS requests. It supports methods such as GET, POST, PUT, PATCH and DELETE.

**Q2. What is the difference between URI and get_url?**

- URI: Interacts with APIs and HTTP services. Supports authentication, headers, request bodies and response validation.
- get_url: Primarily downloads files from HTTP, HTTPS or FTP URLs.

**Q3. How do you check whether an application is running after deployment?**

I use the URI module to call the application's health endpoint and validate the HTTP status code. I can combine it with `register`, `until`, `retries`, and `delay` to wait until the application becomes healthy.

**Q4. What is the purpose of `return_content`?**

It allows Ansible to return the HTTP response body so we can inspect it or use it in subsequent tasks.

**Q5. What is the difference between HTTP 200 and 201?**

- 200: Request was successful.
- 201: A resource was successfully created.

**Q6. Can the URI module communicate with APIs requiring authentication?**

Yes. It supports basic authentication and custom authentication headers, including bearer tokens.

---

# 17. Practice Tasks

Try these yourself using your Ansible controller and EC2 instances.

| Level | Task |
|---|---|
| Beginner | Check whether Google is accessible using URI. |
| Beginner | Check an application running on port 8080. |
| Beginner | Display the HTTP status code using `register`. |
| Intermediate | Fetch JSON data from a REST API. |
| Intermediate | Create a resource using POST. |
| Intermediate | Send an Authorization Bearer token. |
| Advanced | Check Spring Boot health after deployment. |
| Advanced | Implement automatic retries until the application becomes healthy. |
| Real-world | Deploy an application using systemd and verify it using URI. |

**Official documentation:** [Ansible URI Module Documentation](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/uri_module.html?utm_source=chatgpt.com)

### My recommendation

For DevOps work, focus especially on these five URI concepts:

1. `GET` – Check website and application availability.
2. `POST` – Send data to REST APIs.
3. `headers` – Authenticate with APIs.
4. `register` – Capture API responses.
5. `until`, `retries`, and `delay` – Wait for applications to become healthy.

These are particularly useful when automating deployments with Ansible, Jenkins, Docker, AWS and Kubernetes.
