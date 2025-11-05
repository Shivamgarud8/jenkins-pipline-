# 🚀 **Automated Static Website Deployment using Jenkins Pipeline**

> 🧠 This project demonstrates a complete **CI/CD Pipeline** that automatically **clones, builds, and deploys** a static website to an **NGINX web server** whenever a change is pushed to the GitHub repository!

---

## 🌐 **Live Project Demo**

🔗 **Deployed URL:** [http://13.49.80.18/jenkins-pipline-/index.html](http://13.49.80.18/jenkins-pipline-/index.html)

---

## 🧩 **Project Workflow Summary**

| 🧱 Step | ⚙️ Description | 🧰 Tools/Technologies |
|:--------|:---------------|:--------------------|
| **1️⃣ Create Jenkinsfile** | Define pipeline stages – clone, build, and deploy. | Jenkins, Groovy Script |
| **2️⃣ Clone Repository** | Pull the latest version of the code from GitHub using the Jenkins pipeline. | Git, Jenkins |
| **3️⃣ Build Stage** | Prepare the static files from the cloned project. | Shell Script |
| **4️⃣ Deploy Stage** | Copy project files from Jenkins workspace to the NGINX web directory `/var/www/html/jenkins-pipline-/`. | Linux Commands, NGINX |
| **5️⃣ Add Webhook** | Set up a **GitHub → Jenkins Webhook** to trigger pipeline automatically whenever a new commit is pushed. | GitHub Webhooks |
| **6️⃣ Access Website** | Once the pipeline completes, the static website goes live instantly. | Web Browser |

---


# 🔧 **Jenkins Job — Step-by-Step Setup (Pipeline from SCM)**

Follow these steps to create a **Jenkins Pipeline Job** that automatically pulls your **Jenkinsfile** from GitHub and deploys your static website seamlessly.  

---

## 🧱 **1️⃣ Create a New Jenkins Job**

- In Jenkins, click **“New Item”**
- Enter **Job Name:** `jenkins-pipline-deploy` *(or any name you prefer)*
- Select **Pipeline**
- Click **OK**

---

## 📝 **2️⃣ General Configuration (Optional)**

- **Description:**  
  `Automated static website deploy — clones repo, builds, copies to /var/www/html/jenkins-pipline-/ and prints live URL.`

---

## ⚙️ **3️⃣ Pipeline Definition (Important)**

| Setting | Value |
|:--------|:------|
| **Definition** | `Pipeline script from SCM` |
| **SCM** | `Git` |
| **Repository URL** | `https://github.com/Shivamgarud8/jenkins-pipline-.git` |
| **Credentials** | `- none -` *(if your repo is public)* <br>🔒 *If private → Add credentials → Select “Username with password” or “SSH Username with private key”* |
| **Branches to build (Branch Specifier)** | `*/main` *(or `*/master` depending on your default branch)* |
| **Repository browser** | *(Auto / Default)* |
| **Script Path** | `Jenkinsfile` *(if inside a subfolder: e.g., `app/Jenkinsfile`)* |

✅ **This configuration tells Jenkins to pull the Jenkinsfile from the repository and execute it automatically.**

---

## 🔔 **4️⃣ Build Triggers (Connect with GitHub Webhook)**

- Check ✅ **“GitHub hook trigger for GITScm polling”**  
  *(This enables Jenkins to trigger the pipeline automatically when new code is pushed.)*

📌 **Alternative:**  
If you don’t have a webhook setup, you can use  
**“Poll SCM”** → set schedule like `H/5 * * * *` to check every 5 minutes *(not recommended if webhook is available).*

---

## 🚀 **5️⃣ Save & Run the Pipeline**

- Click **Save**
- Click **Build Now** to run the pipeline manually for the first time
- Once successful, GitHub Webhook will automatically trigger future builds upon new commits

---

## ✅ **Result**

Every new push to your GitHub repository will:

1. Trigger the Jenkins pipeline automatically  
2. Clone the latest version of your project  
3. Build and deploy files to `/var/www/html/jenkins-pipline-/`  
4. Make your updated static site instantly live 🌍  

---

## 🧠 **Pro Tip**

For a fully automated experience, make sure your **GitHub Webhook** is correctly set up at:


---

👨‍💻 **Developed By:**  
**Shivam Garud**  
🧠 *DevOps & Cloud Enthusiast*  
💼 *Automating deployments, one pipeline at a time!*  
🌐 [GitHub Profile](https://github.com/Shivamgarud8)



# 🚀 **Automated Static Website Deployment using Jenkins Pipeline**

> 🧠 This project demonstrates a complete **CI/CD Pipeline** that automatically **clones, builds, and deploys** a static website to an **NGINX web server** whenever a change is pushed to the GitHub repository!

---

## 🌐 **Live Project Demo**

🔗 **Deployed URL:** [http://13.49.80.18/jenkins-pipline-/index.html](http://13.49.80.18/jenkins-pipline-/index.html)

---

## 🧩 **Project Workflow Summary**

| 🧱 Step | ⚙️ Description | 🧰 Tools/Technologies |
|:--------|:---------------|:--------------------|
| **1️⃣ Create Jenkinsfile** | Define pipeline stages – clone, build, and deploy. | Jenkins, Groovy Script |
| **2️⃣ Clone Repository** | Pull the latest version of the code from GitHub using the Jenkins pipeline. | Git, Jenkins |
| **3️⃣ Build Stage** | Prepare the static files from the cloned project. | Shell Script |
| **4️⃣ Deploy Stage** | Copy project files from Jenkins workspace to the NGINX web directory `/var/www/html/jenkins-pipline-/`. | Linux Commands, NGINX |
| **5️⃣ Add Webhook** | Set up a **GitHub → Jenkins Webhook** to trigger pipeline automatically whenever a new commit is pushed. | GitHub Webhooks |
| **6️⃣ Access Website** | Once the pipeline completes, the static website goes live instantly. | Web Browser |

---


# 🔧 **Jenkins Job — Step-by-Step Setup (Pipeline from SCM)**

Follow these steps to create a **Jenkins Pipeline Job** that automatically pulls your **Jenkinsfile** from GitHub and deploys your static website seamlessly.  

---

## 🧱 **1️⃣ Create a New Jenkins Job**

- In Jenkins, click **“New Item”**
- Enter **Job Name:** `jenkins-pipline-deploy` *(or any name you prefer)*
- Select **Pipeline**
- Click **OK**

---

## 📝 **2️⃣ General Configuration (Optional)**

- **Description:**  
  `Automated static website deploy — clones repo, builds, copies to /var/www/html/jenkins-pipline-/ and prints live URL.`

---

## ⚙️ **3️⃣ Pipeline Definition (Important)**

| Setting | Value |
|:--------|:------|
| **Definition** | `Pipeline script from SCM` |
| **SCM** | `Git` |
| **Repository URL** | `https://github.com/Shivamgarud8/jenkins-pipline-.git` |
| **Credentials** | `- none -` *(if your repo is public)* <br>🔒 *If private → Add credentials → Select “Username with password” or “SSH Username with private key”* |
| **Branches to build (Branch Specifier)** | `*/main` *(or `*/master` depending on your default branch)* |
| **Repository browser** | *(Auto / Default)* |
| **Script Path** | `Jenkinsfile` *(if inside a subfolder: e.g., `app/Jenkinsfile`)* |

✅ **This configuration tells Jenkins to pull the Jenkinsfile from the repository and execute it automatically.**

---

## 🔔 **4️⃣ Build Triggers (Connect with GitHub Webhook)**

- Check ✅ **“GitHub hook trigger for GITScm polling”**  
  *(This enables Jenkins to trigger the pipeline automatically when new code is pushed.)*

📌 **Alternative:**  
If you don’t have a webhook setup, you can use  
**“Poll SCM”** → set schedule like `H/5 * * * *` to check every 5 minutes *(not recommended if webhook is available).*

---

## 🚀 **5️⃣ Save & Run the Pipeline**

- Click **Save**
- Click **Build Now** to run the pipeline manually for the first time
- Once successful, GitHub Webhook will automatically trigger future builds upon new commits

---

## ✅ **Result**

Every new push to your GitHub repository will:

1. Trigger the Jenkins pipeline automatically  
2. Clone the latest version of your project  
3. Build and deploy files to `/var/www/html/jenkins-pipline-/`  
4. Make your updated static site instantly live 🌍  

---

## 🧠 **Pro Tip**

For a fully automated experience, make sure your **GitHub Webhook** is correctly set up at:


---

---
👩‍🏫 **Guided and Supported by [Trupti Mane Ma’am](https://github.com/iamtruptimane)**  
---

👨‍💻 **Developed By:**  
**Shivam Garud**  
🧠 *DevOps & Cloud Enthusiast*  
💼 *Automating deployments, one pipeline at a time!*  
🌐 [GitHub Profile](https://github.com/Shivamgarud8)
🌐 [Medium blog](https://medium.com/@shivam.garud2011)

