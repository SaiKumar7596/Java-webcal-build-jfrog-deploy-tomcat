
# ☁️ Java Web Calculator Deployment using JFrog Artifactory, Maven & Tomcat on AWS EC2

## 📘 Overview
This guide demonstrates a **complete CI/CD-like workflow** for a Java Web Application using:
- **Build Server** → Builds and deploys artifacts to **JFrog Artifactory**
- **JFrog Server** → Hosts and manages Maven artifacts
- **Deploy Server** → Runs **Tomcat** to serve the WAR file

---

## 🧩 Architecture
```

[ Developer Code ]
↓
[ Build Server (Maven) ]
↓
Upload WAR → [ JFrog Artifactory ]
↓
Download WAR → [ Deploy Server (Tomcat) ]
↓
End User Access

````

---

## 🖥️ 1. Setup Build Server

### Launch EC2 Instance
1. Open AWS EC2 console and click **Launch Instance**
2. Choose:
   - **AMI**: Ubuntu 22.04 LTS
   - **Instance Type**: `t2.micro` (minimum)
   - **Security Group**: Allow inbound **SSH (22)** from your IP
   - **Key Pair**: Choose or create a new one (e.g., `build-key`)
3. Name the instance: `build-server`

<img width="602" height="263" alt="image" src="https://github.com/user-attachments/assets/7d269848-23a8-49fb-a037-62674c2d0192" />

<img width="602" height="271" alt="image" src="https://github.com/user-attachments/assets/156292a6-fa56-4d59-b7c2-924f58974921" />

<img width="602" height="267" alt="image" src="https://github.com/user-attachments/assets/476bb773-b553-449a-b72d-3b67baa10fff" />

### Connect to Instance
```bash
ssh -i /path/to/build-key.pem ubuntu@<BUILD_SERVER_PUBLIC_IP>
````

### Set Hostname

```bash
sudo hostnamectl set-hostname build-server
sudo reboot
```

Re-connect after reboot.

<img width="602" height="74" alt="image" src="https://github.com/user-attachments/assets/c2481112-e000-48f2-8b87-92a066a62f1e" />

---

## ⚙️ Install Java and Maven

```bash
sudo apt-get update -y
sudo apt-get install -y openjdk-17-jdk maven
java -version
mvn -version
```

<img width="602" height="132" alt="image" src="https://github.com/user-attachments/assets/c503a144-fa9b-4a6b-9ba4-c4d615022456" />

---

## 📦 Clone Application Code

```bash
cd ~
git clone https://github.com/mrtechreddy/Java-Web-Calculator-App.git
cd Java-Web-Calculator-App
```
<img width="602" height="164" alt="image" src="https://github.com/user-attachments/assets/33f3d127-1467-4619-9d5c-ec0aed78dcaf" />

---

## 🚀 2. Setup Deploy Server (Tomcat)

### Launch EC2 Instance

1. Name: **deploy-server**
2. Allow inbound ports:

   * **22** (SSH)
   * **8080** (Tomcat)
3. Reuse the same key or create new.

<img width="602" height="270" alt="image" src="https://github.com/user-attachments/assets/c63e9c23-f98f-496b-997f-62343c1483f4" />

<img width="602" height="290" alt="image" src="https://github.com/user-attachments/assets/64e9dca7-4eb4-4d18-8f17-21f090034fdf" />

### Connect and Configure Hostname

```bash
ssh -i /path/to/deploy-key.pem ubuntu@<DEPLOY_SERVER_PUBLIC_IP>
sudo hostnamectl set-hostname deploy-server
sudo reboot
```
<img width="602" height="62" alt="image" src="https://github.com/user-attachments/assets/49d38295-afae-465f-9212-765f78ddaee6" />

---

## 🧰 Install & Start Tomcat

```bash
sudo apt-get update -y
sudo apt-get install -y openjdk-17-jre-headless
java -version
```

<img width="602" height="79" alt="image" src="https://github.com/user-attachments/assets/2a639228-ec8b-462b-aca4-cb8c24f7449d" />


### Download and Start Tomcat

```bash
cd /home/ubuntu
wget https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.109/bin/apache-tomcat-9.0.109.tar.gz
tar -xvzf apache-tomcat-9.0.109.tar.gz
cd apache-tomcat-9.0.109
./bin/startup.sh
```
<img width="602" height="183" alt="image" src="https://github.com/user-attachments/assets/e6f0396f-e48f-41a1-86f7-b4f21beefa84" />

<img width="602" height="166" alt="image" src="https://github.com/user-attachments/assets/241c8150-c104-4c49-8c2f-0d01f9661e11" />


### Verify Tomcat

* Process check: `ps aux | grep tomcat`
* Browser: `http://<DEPLOY_SERVER_PUBLIC_IP>:8080/`


<img width="602" height="236" alt="image" src="https://github.com/user-attachments/assets/2c9907ee-a6f1-45df-8190-801084cb8096" />

<img width="602" height="219" alt="image" src="https://github.com/user-attachments/assets/834b29fa-7d70-4f6a-8000-268c7f327ee8" />

---

## 👨‍💻 Configure Tomcat Manager (Optional)

```bash
sudo vi /home/ubuntu/apache-tomcat-9.0.109/conf/tomcat-users.xml
```

Add:

```xml
<role rolename="manager-gui"/>
<role rolename="manager-script"/>
<user username="admin" password="admin" roles="manager-gui,manager-script"/>
```

If access is restricted:

```bash
sudo vi /home/ubuntu/apache-tomcat-9.0.109/webapps/manager/META-INF/context.xml
sudo vi /home/ubuntu/apache-tomcat-9.0.109/webapps/host-manager/META-INF/context.xml
```

Remove any `<Valve>` entries limiting IP access.

Restart Tomcat:

```bash
/home/ubuntu/apache-tomcat-9.0.109/bin/shutdown.sh
/home/ubuntu/apache-tomcat-9.0.109/bin/startup.sh
```

<img width="602" height="161" alt="image" src="https://github.com/user-attachments/assets/f0f5f9f1-167e-45b5-b776-846a6437e061" />

<img width="602" height="320" alt="image" src="https://github.com/user-attachments/assets/ec771e5c-8325-4e04-92d0-236020285752" />

---

## 📦 3. Setup JFrog Artifactory Server

### Launch EC2 Instance

* **Name:** `jfrog-server`
* **Instance Type:** `t2.medium` (minimum)
* **Allow Ports:** `22`, `8081`, `8082`
* **Select storage minimum:** '30GB'
<img width="602" height="259" alt="image" src="https://github.com/user-attachments/assets/1d0dc15c-54fe-4d8b-825a-3079a14a89ee" />

<img width="602" height="92" alt="image" src="https://github.com/user-attachments/assets/08db25f2-6d4d-41d8-a10f-a7bea6236e12" />

<img width="602" height="252" alt="image" src="https://github.com/user-attachments/assets/35ad1f2b-75a5-41de-9986-53193b07bbbc" />

<img width="602" height="72" alt="image" src="https://github.com/user-attachments/assets/ce778fea-e74f-4a64-95df-e59a999ac7d8" />

<img width="602" height="293" alt="image" src="https://github.com/user-attachments/assets/09d53896-ecd9-4d0c-8d30-82cf4542df7a" />


### Configure and Install

```bash
sudo hostnamectl set-hostname jfrog-server
sudo init 6
```
<img width="602" height="46" alt="image" src="https://github.com/user-attachments/assets/fe3e0806-9dc9-4d6d-b5e9-8708a3b7790d" />


```
sudo apt update -y
sudo apt install -y openjdk-17-jre-headless wget net-tools
java -version
```

<img width="602" height="86" alt="image" src="https://github.com/user-attachments/assets/1f4b8722-9a74-4e7c-8519-dd01d0ea45bb" />


### Download and Install Artifactory

```bash
wget https://releases.jfrog.io/artifactory/artifactory-debs/pool/jfrog-artifactory-oss/jfrog-artifactory-oss-7.77.5.deb
sudo dpkg -i jfrog-artifactory-oss-7.77.5.deb
```

<img width="602" height="178" alt="image" src="https://github.com/user-attachments/assets/ec00a3ca-c58c-4c06-81cb-09e86f83deba" />

### Start and Enable Service

```bash
sudo systemctl start artifactory
sudo systemctl enable artifactory
sudo systemctl status artifactory
```

You should see:
`Active: active (running)`

<img width="602" height="253" alt="image" src="https://github.com/user-attachments/assets/fb282612-13a5-4f40-97bc-fb3f493041bd" />

Optional logs:

```bash
tail -f /opt/jfrog/artifactory/var/log/console.log
```

---

## 🌐 Access Artifactory UI

Visit:

```
http://<JFROG_SERVER_PUBLIC_IP>:8081/
```

<img width="602" height="281" alt="image" src="https://github.com/user-attachments/assets/26f41530-3398-4ffc-922f-97ecb19ff079" />

<img width="602" height="260" alt="image" src="https://github.com/user-attachments/assets/21aa3308-eac5-47bc-8ec0-95adce4df4ea" />


### Default Login:

* Username: **admin**
* Password: **password**

### First-Time Setup:

1. Change password (e.g., `Admin@123`)
2. Skip Enterprise license
3. Skip proxy setup
4. Choose **Quick Setup**

<img width="602" height="234" alt="image" src="https://github.com/user-attachments/assets/b21a66b8-e367-4986-a9e9-69f629fedc4f" />

<img width="602" height="306" alt="image" src="https://github.com/user-attachments/assets/4426c302-3bf8-4a11-9198-aba001494d6e" />


---

## 🏗️ Create Maven Repository

Inside Artifactory:

```
Admin → Repositories → Local → New Maven Repository
```

* **Repository Name:** `libs-release-local`
* **Type:** Maven
* Click **Save**

<img width="602" height="276" alt="image" src="https://github.com/user-attachments/assets/5879040c-a297-4079-a8bc-0aa26eb241c8" />

<img width="602" height="224" alt="image" src="https://github.com/user-attachments/assets/c6c53ae9-c165-4695-923e-c6a71110c432" />


---

## ⚙️ Configure Maven (Build Server)

### Edit Maven Settings

```bash
sudo vi /etc/maven/settings.xml
```

Add credentials:

```xml
<servers>
  <server>
    <id>jfrog-release</id>
    <username>admin</username>
    <password>Admin@123</password>
  </server>
</servers>
```
<img width="602" height="165" alt="image" src="https://github.com/user-attachments/assets/0757345a-0c1b-4f8f-aec4-629469391a7f" />

### Update Project `pom.xml`

```xml
<distributionManagement>
  <repository>
    <id>jfrog-release</id>
    <name>JFrog Maven Releases</name>
    <url>http://<JFROG_SERVER_PUBLIC_IP>:8081/artifactory/libs-release-local</url>
  </repository>
</distributionManagement>
```

<img width="602" height="83" alt="image" src="https://github.com/user-attachments/assets/49032568-2049-4acb-8e6a-1d3765827481" />

---

## 🏗️ Build & Deploy Artifact

```bash
cd ~/Java-Web-Calculator-App
mvn clean
mvn package
```

<img width="602" height="79" alt="image" src="https://github.com/user-attachments/assets/df29466a-8af0-450e-8cf7-2e56e5434813" />

<img width="602" height="145" alt="image" src="https://github.com/user-attachments/assets/dd463662-9aba-4e30-bfed-f356afc108bd" />

<img width="602" height="154" alt="image" src="https://github.com/user-attachments/assets/82ed3248-21c2-4ebe-9cba-b5654f30a107" />

```
mvn deploy
```

<img width="602" height="109" alt="image" src="https://github.com/user-attachments/assets/295fe464-9dea-41dc-9c7b-18a5d1cffdc3" />

<img width="602" height="118" alt="image" src="https://github.com/user-attachments/assets/7963588d-fe22-4468-a929-d6f1d33156f0" />



This uploads the WAR file to Artifactory.

---

## 📂 Verify in Artifactory

Go to **Application → Artifacts → libs-release-local**, then expand:

```
libs-release-local
 └── com
      └── web
           └── cal
                └── webapp-add
                     └── 0.0.1
```

You should see:

* `webapp-add-0.0.1.war`
* `webapp-add-0.0.1.pom`
* `maven-metadata.xml`


<img width="602" height="292" alt="image" src="https://github.com/user-attachments/assets/28af85ea-3581-4c01-9b0c-30e0a8bad23e" />

<img width="602" height="127" alt="image" src="https://github.com/user-attachments/assets/07d568a3-624c-44bd-85b0-e6becce8e49e" />


---

## ⬇️ Download WAR on Deploy Server

```bash
cd /home/ubuntu
wget --auth-no-challenge --user=admin --password='Admin@123' \
http://<JFROG_SERVER_PUBLIC_IP>:8081/artifactory/libs-release-local/com/web/cal/webapp-add/0.0.1/webapp-add-0.0.1.war
```

Verify:

```bash
ls -lh webapp-add-0.0.1.war
```
<img width="602" height="171" alt="image" src="https://github.com/user-attachments/assets/9588725f-cc4d-4bb7-93d8-07d3ef2e6e5f" />

---

## 🚀 Deploy WAR to Tomcat

```bash
mv webapp-add-0.0.1.war /home/ubuntu/apache-tomcat-9.0.109/webapps/
```

<img width="602" height="116" alt="image" src="https://github.com/user-attachments/assets/3d2c1c40-ec37-4086-af20-ca9ab6ed9dd7" />

Restart Tomcat (optional):

```bash
/home/ubuntu/apache-tomcat-9.0.109/bin/shutdown.sh
/home/ubuntu/apache-tomcat-9.0.109/bin/startup.sh
```

Access your app:

```
http://<DEPLOY_SERVER_PUBLIC_IP>:8080/webapp-add/
```


✅ You should see the **Java Web Calculator** running.

<img width="602" height="51" alt="image" src="https://github.com/user-attachments/assets/a2639349-3ccb-4ae4-9f1f-7af2d6b6d4a4" />

<img width="602" height="241" alt="image" src="https://github.com/user-attachments/assets/1d8463f3-e585-4cad-8ce1-1d84bba1bf70" />


---

## 🧠 Notes & Best Practices

* Always use **t2.medium or higher** for JFrog.
* Keep ports `22`, `8080`, `8081`, `8082` open only to trusted IPs.
* For production: integrate **NGINX reverse proxy + SSL** for security.
* Use **Maven profiles** for multiple environments (dev/test/prod).

---

## 📚 Summary

| Component     | Purpose                          | Example Hostname | Key Ports      |
| ------------- | -------------------------------- | ---------------- | -------------- |
| Build Server  | Build Java app & deploy to JFrog | build-server     | 22             |
| JFrog Server  | Maven artifact repository        | jfrog-server     | 22, 8081, 8082 |
| Deploy Server | Runs Tomcat app server           | deploy-server    | 22, 8080       |

---

## 🏁 Final Result

Your full deployment pipeline is now live:

```
Code → Maven Build → JFrog Artifactory → Tomcat Deployment
```

