### 🧩 **Project and Technology**

**Q1. Currently you are working for which project?**
I’m currently working on a **CI/CD Automation and Cloud Infrastructure Management project** for an enterprise-level application hosted on **AWS**.

---

**Q2. Which technology are there in this project?**
We are using **AWS (EC2, S3, IAM, RDS, EKS)**, **Jenkins**, **GitHub**, **Docker**, **Kubernetes**, **Ansible**, **Terraform**, **SonarQube**, and **Linux (Amazon Linux/Ubuntu)**.

---

**Q3. What technology-based product project it is?**
It’s a **cloud-native DevOps automation project** focused on automating build, deployment, monitoring, and scaling of microservices using **CI/CD pipelines** and **Kubernetes orchestration**.

---

### ⚙️ **Challenges and Responsibilities**

**Q4. What are the challenges you are facing in the current project?**
Some key challenges include:

* Handling versioning conflicts in microservices deployments.
* Managing Kubernetes scaling during traffic spikes.
* Maintaining secure access (IAM, SSH keys).
* Reducing build time and optimizing Jenkins pipelines.

---

**Q5. What are your roles and responsibilities for the current project?**

* Setup and maintain CI/CD pipelines in Jenkins.
* Manage infrastructure using Terraform.
* Automate server configuration using Ansible.
* Monitor deployments in AWS CloudWatch.
* Containerize applications using Docker and deploy on Kubernetes.
* Ensure code quality via SonarQube integration.

---

### 🌿 **Git and Branching**

**Q6. What is branching strategy?**
A branching strategy defines how branches are created and merged in Git. Common strategies include:

* **Git Flow** (feature/develop/release/master)
* **GitHub Flow** (feature → main)
* **Trunk-based development**

---

**Q7. What is the difference between main branch and master branch?**
Functionally both are same; the **main branch** is just the newer naming convention replacing **master** for inclusivity reasons.
`main` = default branch name now.

---

**Q8. How to connect with GitHub if I forgot the password?**
You can use **SSH key authentication** or **GitHub Personal Access Token (PAT)** instead of a password.
Steps:

1. Generate SSH key → `ssh-keygen -t rsa`
2. Add public key to GitHub → *Settings → SSH Keys*
3. Use `git clone git@github.com:user/repo.git`

---

### 🐧 **Linux**

**Q9. How can you rate yourself in Linux out of 5?**
I would rate myself **4/5**, as I’m confident in server management, networking, file systems, and shell scripting.

---

**Q10. Which Linux version you're using in your project?**
We’re using **Amazon Linux 2** and **Ubuntu 22.04 LTS**.

---

**Q11. What is the difference between a major Linux and Ubuntu?**

* **Linux** = Kernel (core OS).
* **Ubuntu** = A Linux *distribution* (based on Debian) with UI and tools preconfigured.

---

**Q12. What is the difference between wget and curl command?**

* **wget** → For downloading files from URLs.
* **curl** → For transferring data (GET, POST, PUT, etc.) via HTTP/FTP; more flexible for APIs.

---

**Q13. What is `awk` command in Linux?**
`awk` is a text processing tool used to extract and manipulate data from files.
Example:

```bash
awk '{print $1, $3}' file.txt
```

---

**Q14. How to check free space in Linux?**

```bash
df -h
```

→ Displays disk space usage in human-readable format.

---

**Q15. What is a group in Linux?**
A **group** is a collection of users who share the same permissions for files/directories.

---

**Q16. Can we check which users belong to a particular group?**
Yes, using:

```bash
getent group groupname
```

or

```bash
grep groupname /etc/group
```

---

### 🧪 **SonarQube**

**Q17. What is Quality Profile in Sonar?**
A **Quality Profile** defines the set of rules against which code is analyzed — e.g., naming conventions, security checks, complexity.

---

**Q18. Suppose my code quality fails then what we will do?**

* Review SonarQube report.
* Fix code as per failed rules.
* Run the pipeline again until the quality gate passes.

---

### 🧰 **Jenkins**

**Q19. What is master and slave in Jenkins?**

* **Master**: Controls Jenkins jobs and schedules builds.
* **Slave (Agent)**: Executes builds assigned by master.

---

**Q20. If master node fails then what will happen?**
Jobs and configurations are lost temporarily. Agents won’t execute tasks until master recovers or backup is restored.

---

**Q21. Suppose there are 10 jobs in master and suddenly master went down. Is there any way to run the job?**
No, jobs can’t run without master; but if Jenkins is set up in **HA (High Availability)** mode or backed up, jobs can resume from backup.

---

**Q22. Can you write Jenkins pipeline?**
Yes, example:

```groovy
pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        sh 'mvn clean package'
      }
    }
    stage('Deploy') {
      steps {
        sh 'ansible-playbook deploy.yml'
      }
    }
  }
}
```

---

**Q23. Can you write one more stage in the pipeline?**
Yes:

```groovy
stage('Test') {
  steps {
    sh 'mvn test'
  }
}
```

---

**Q24. Suppose I give same name to two stages in Jenkins. What will happen?**
It’s invalid; Jenkins will **throw an error** or **overwrite** the earlier stage’s result.

---

**Q25. Suppose the first stage fails in my job, then what will happen with the 2nd stage?**
By default, pipeline stops and subsequent stages **don’t execute**.

---

**Q26. Suppose the first stage fails but I don’t want to stop my pipeline. How do you configure it?**
Use `catchError` or `continueOnFailure` logic:

```groovy
stage('Build') {
  steps {
    catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') {
      sh 'exit 1'
    }
  }
}
```

---

**Q27. What are the plugins you're using in Jenkins?**

* GitHub Plugin
* Pipeline Plugin
* Ansible Plugin
* SonarQube Scanner
* Docker Plugin
* Email Extension Plugin

---

**Q28. I have two jobs. One job should trigger the 2nd job. How to configure it?**
Use **“Build other projects”** option or in pipeline:

```groovy
build job: 'Job2'
```

---

### ⚡ **Ansible**

**Q29. Write Ansible playbook.**

```yaml
---
- hosts: webservers
  become: yes
  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present
```

---

**Q30. In your project where you use Ansible?**
We use Ansible for:

* Server provisioning
* Configuration management
* Deploying Docker containers and applications.

---

**Q31. I want to copy file from one server to another. How do you do it?**
Using `scp` or Ansible `copy`/`fetch` module.
Example:

```bash
scp file.txt user@server:/path/
```

---

**Q32. How one machine can access another machine directly?**
By using **SSH key-based authentication**:

```bash
ssh-keygen
ssh-copy-id user@target_server
```

---

### 🐳 **Docker**

**Q33. Can you explain Docker?**
Docker is a **containerization tool** that packages applications with dependencies into portable containers that run anywhere.

---

**Q34. Can you explain Dockerfile and write one?**
A **Dockerfile** defines the instructions to build a Docker image.

```dockerfile
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y nginx
COPY . /var/www/html
CMD ["nginx", "-g", "daemon off;"]
```

---

**Q35. What is the difference between RUN and CMD in Docker?**

* **RUN**: Executes at build time (creates image layer).
* **CMD**: Executes when the container starts.

---

**Q36. What is the difference between CMD and ENTRYPOINT?**

* **CMD** provides default arguments.
* **ENTRYPOINT** makes the container behave like an executable command.

---

### ☸️ **Kubernetes**

**Q37. What is a Pod?**
Pod is the **smallest deployable unit** in Kubernetes that runs one or more containers.

---

**Q38. Can you write a pod manifest?**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mypod
spec:
  containers:
    - name: nginx
      image: nginx
      ports:
        - containerPort: 80
```

---

**Q39. How do you create pods in a project?**
Using:

```bash
kubectl apply -f pod.yaml
```

or via Deployment manifests.

---

**Q40. What is StatefulSet in Kubernetes? Where do we use that?**
StatefulSet manages **stateful applications** — where pod identity and storage must persist (e.g., databases like MySQL, Cassandra).

---

**Q41. If we already have Deployment then what is the purpose of StatefulSet?**
Deployment is for **stateless apps** (e.g., web servers).
StatefulSet is for **stateful apps** requiring fixed pod names and persistent storage.

---

### ☁️ **AWS**

**Q42. I lost the PEM file of the EC2. How do we connect that?**

* Create a new key pair.
* Stop instance → detach its volume → attach to another instance → edit `authorized_keys` file with new public key → reattach and start.

---

### 🔒 **Networking**

**Q43. What is NACL?**
**Network Access Control List (NACL)** is a **stateless** firewall at the **subnet level** in AWS controlling inbound and outbound traffic.

