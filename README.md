# DevOps Lab Notes

## Jenkins

### Unlock Jenkins

If Jenkins is still on the **Unlock Jenkins** page, use:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

### Forgot Jenkins Username

```bash
sudo ls /var/lib/jenkins/users
```

### Default Credentials (For Safety)

* Username: `admin`
* Password: `admin`

---

## Git

### Remove Existing Git Credentials

```bash
git credential-manager erase
```

---

## Useful Links

* DevOps Lab: https://devops.byus4u.in/
* Temporary Clipboard: https://cl1p.net/dd

---

## Docker Installation

### Force Installation Commands

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg lsb-release
sudo sh
sudo systemctl enable --now docker
docker --version
```

---

## Kubernetes Installation

### Force Installation Commands

```bash
sudo apt update
sudo apt install -y apt-transport-https ca-certificates curl

sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

sudo apt install -y kubelet kubeadm kubectl

kubectl version --client
```

---

## Selenium Installation

### Force Installation Commands

```bash
sudo apt update

sudo apt install -y python3 python3-pip

pip3 install selenium
pip3 install webdriver-manager

python3 -c "import selenium; print(selenium.__version__)"
```

---

## Jenkins Installation

### Force Installation Commands

```bash
sudo apt update

sudo apt install -y openjdk-21-jdk

sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null

sudo apt install -y jenkins

sudo systemctl enable --now jenkins
```

---

## Jenkins Token

```
devops123
```

### Question 1

### List any five Git commands and their usage.

| Command                      | Usage                           |
| ---------------------------- | ------------------------------- |
| `git init`                   | Creates a new Git repository.   |
| `git clone <repository_url>` | Copies an existing repository.  |
| `git add <file_name>`        | Adds files to the staging area. |
| `git commit -m "message"`    | Saves staged changes locally.   |
| `git push origin main`       | Uploads commits to GitHub.      |

---

### Question 2

### List any five Docker commands and their usage.

| Command                          | Usage                               |
| -------------------------------- | ----------------------------------- |
| `docker pull <image_name>`       | Downloads an image from Docker Hub. |
| `docker build -t <image_name> .` | Builds a Docker image.              |
| `docker images`                  | Lists all downloaded images.        |
| `docker run <image_name>`        | Runs a container.                   |
| `docker ps`                      | Displays running containers.        |

---

### Question 3

### List any five Kubernetes commands and their usage.

| Command                                          | Usage                 |
| ------------------------------------------------ | --------------------- |
| `kubectl get pods`                               | Displays all pods.    |
| `kubectl get deployments`                        | Lists deployments.    |
| `kubectl create deployment --image=<image_name>` | Creates a deployment. |
| `kubectl describe pod <pod_name>`                | Shows pod details.    |
| `kubectl delete pod <pod_name>`                  | Deletes a pod.        |

