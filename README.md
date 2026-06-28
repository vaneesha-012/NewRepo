DEVOPS LAB NOTES

1. Jenkins

1.1 Unlock Jenkins

If Jenkins is still on the Unlock Jenkins page, use:

- sudo cat /var/lib/jenkins/secrets/initialAdminPassword

1.2 Forgot Jenkins Username

- sudo ls /var/lib/jenkins/users

1.3 Default Credentials

• Username: admin
• Password: admin


2. Git

2.1 Remove Existing Credentials

- git credential-manager erase


3. Useful Links

• https://devops.byus4u.in/
• https://cl1p.net/dd


4. Docker Installation

4.1 Force Installation Commands

- sudo apt update
- sudo apt install -y ca-certificates curl gnupg lsb-release
- sudo sh
- sudo systemctl enable --now docker
- docker --version


5. Kubernetes Installation

5.1 Force Installation Commands

- sudo apt update
- sudo apt install -y apt-transport-https ca-certificates curl
- sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
- sudo apt install -y kubelet kubeadm kubectl
- kubectl version --client


6. Selenium Installation

6.1 Force Installation Commands

- sudo apt update
- sudo apt install -y python3 python3-pip
- pip3 install selenium
- pip3 install webdriver-manager
- python3 -c "import selenium; print(selenium.__version__)"


7. Jenkins Installation

7.1 Force Installation Commands

- sudo apt update
- sudo apt install -y openjdk-21-jdk
- sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null
- sudo apt install -y jenkins
- sudo systemctl enable --now jenkins


8. Jenkins Token

- devops123
