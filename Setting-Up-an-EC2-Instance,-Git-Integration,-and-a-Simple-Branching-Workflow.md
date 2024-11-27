### **Setting Up an EC2 Instance, Git Integration, and a Simple Branching Workflow**

Here’s a step-by-step guide I’ve put together to show how I set up an EC2 instance, got Git working with my private repository, and organised the project using a straightforward source control system. This approach keeps things simple while making sure I’ve got a solid, production-ready workflow. 

---

## **Step 1: Create an EC2 Instance on AWS**

### **Log into AWS**
First things first, I logged into the AWS Management Console. From there, I searched for **EC2** and jumped into the dashboard.

### **Launch an Instance**
- **Choose AMI**: I went with **Ubuntu 20.04 LTS** because it’s stable, reliable, and well-supported.  
- **Instance Type**: Picked a **t2.micro**, which is free-tier eligible and more than capable for this project.  
- **Key Pair Setup**: Created a key pair (named it something like `my-ec2-key`) and downloaded the `.pem` file. Kept it safe in `~/.ssh/` so I could connect to the instance later.  
- **Security Group**:  
  - Opened up **SSH (port 22)** access but only from my IP.  
  - If I needed to run a web server, I’d open **HTTP (port 80)** to everyone (`0.0.0.0/0`).  

After sorting all that, I hit **Launch Instance** and waited for it to finish setting up.

---

## **Step 2: Connect to the EC2 Instance**

### **Find the Public IP**
In the EC2 dashboard, I found the public IPv4 address for my instance. This is what I’d use to connect to it.

### **SSH into the Instance**
On my local machine, I made sure the key file permissions were sorted:
```bash
chmod 400 ~/path/to/my-ec2-key.pem
```

Then, I connected to the instance:
```bash
ssh -i ~/path/to/my-ec2-key.pem ubuntu@<your-ec2-public-ip>
```

And just like that, I was in.

---

## **Step 3: Harden the Security**

### **Enable UFW Firewall**
To keep the server safe, I set up **UFW** (Uncomplicated Firewall):
```bash
sudo apt update
sudo apt install ufw -y
sudo ufw allow OpenSSH
sudo ufw enable
```

### **Disable Password Logins**
To lock things down even further, I disabled password logins and root SSH access:
```bash
sudo nano /etc/ssh/sshd_config
```
I updated these lines to:
```text
PasswordAuthentication no
PermitRootLogin no
```
Then I restarted SSH to apply the changes:
```bash
sudo systemctl restart ssh
```

---

## **Step 4: Install Git and Set Up My Repository**

### **Install Git**
Got Git installed on the server:
```bash
sudo apt update
sudo apt install git -y
```

### **Generate SSH Key for Git**
Since I was working with a private repository, I generated a new SSH key on the instance:
```bash
ssh-keygen -t rsa -b 4096 -C "ec2-instance@example.com"
```
Saved the key to the default location (`/home/ubuntu/.ssh/id_rsa`) and added it to the SSH agent:
```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa
```

### **Add the Key to My Repository**
I added the public key to my Git hosting platform. First, I retrieved the key:
```bash
cat ~/.ssh/id_rsa.pub
```
Then I copied it and added it to **GitHub > Settings > SSH and GPG Keys** (or **GitLab > SSH Keys**).

### **Clone the Repository**
Finally, I cloned my private repository onto the instance using the SSH URL:
```bash
git clone git@github.com:your-username/your-private-repo.git
```

---

## **Step 5: Source Control and Branching**

I kept things straightforward with just two branches: `main` and `development`. 

### **Branching Setup**
- **Main Branch (`main`)**:  
  This is the production branch. It’s the stable version of the code, ready for deployment.  
- **Development Branch (`development`)**:  
  This is where all the active work happens—new features, bug fixes, and updates. Once everything is tested and working, it gets merged into `main`.

### **Why Keep It Simple?**
I didn’t want to overcomplicate things. This two-branch system is easy to manage and ensures:
1. **Main is Stable**: The `main` branch is always ready for deployment.
2. **Development is for Testing**: I can test new code here without worrying about breaking production.
3. **Feature Branches for Big Updates**:  
   If I ever needed to work on a bigger feature, I’d create a temporary feature branch like this:
   ```bash
   git checkout -b feature/new-feature
   ```
   When I’d finished the work, I’d merge it back into `development` and delete the feature branch.

### **Example Workflow**
1. Make changes in `development`:
   ```bash
   git checkout development
   git pull
   git add .
   git commit -m "Added new feature"
   ```
2. Once tested, merge into `main` for deployment:
   ```bash
   git checkout main
   git merge development
   git push
   ```

This way, I always know what’s going on with my code, and I can quickly track or roll back changes if needed.

---

## **Step 6: Automate Security Updates (Optional)**

To make life easier, I set up automatic updates for security patches:
```bash
sudo apt install unattended-upgrades -y
sudo dpkg-reconfigure --priority=low unattended-upgrades
```
I then configured auto-upgrades:
```bash
sudo nano /etc/apt/apt.conf.d/20auto-upgrades
```
Added:
```text
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

---

## **Step 7: Monitor and Test**

### **Test Git Integration**
I made sure the Git setup worked by testing `git pull` and `git push`:
```bash
git pull
git push
```

### **Monitor the Instance**
To keep everything running smoothly, I checked:
- **AWS Security Groups**: Made sure no unnecessary ports were open.  
- **AWS CloudWatch**: Used this to track server metrics like CPU usage, memory, and network activity.

---

## **Why I Use Source Control and Branching**

Source control is non-negotiable. Here’s why:
1. **Track Changes**: I can see what’s changed and who made the changes.
2. **Collaboration**: If anyone else joins the project, Git makes collaboration seamless.
3. **Safe Experimentation**: I can test new ideas without messing up the stable codebase.
4. **Quick Rollbacks**: If something breaks, it’s easy to revert.

By sticking with just `main` and `development`, I’ve kept things simple. It’s easy to manage but still flexible enough for feature work if needed. Plus, it ensures that `main` is always deployment-ready, while `development` is where I can get creative.