# Semester 2 Final Project — Server Deployment Guide

This guide walks you through connecting to your assigned server, installing the required software, and deploying your application.

---

## Table of Contents

1. [Server Assignments](#1-server-assignments)
2. [Connecting via SSH (Terminal)](#2-connecting-via-ssh-terminal)
3. [Connecting via VSCode](#3-connecting-via-vscode)
4. [Installing Required Software](#4-installing-required-software)
5. [Setting Up Your Project](#5-setting-up-your-project)
6. [Installing Dependencies](#6-installing-dependencies)
7. [Environment Variables (.env)](#7-environment-variables-env)
8. [Setting Up Nginx](#8-setting-up-nginx)
9. [Running Your Application with PM2](#9-running-your-application-with-pm2)

---

## 1. Server Assignments

| Name      | IP Address (for SSH)   | Subdomain                      |
| --------- | ---------------------- | ------------------------------ |
| Shen Yang | `188.166.229.255`      | `b16-shenyang.mak3r.dev`       |
| Kenneth   | `167.71.220.58`        | `b16-kenneth.mak3r.dev`        |
| Orient    | `159.223.76.97`        | `b16-orient.mak3r.dev`         |
| Peter     | `188.166.190.202`      | `b16-peter.mak3r.dev`          |
| Dominic   | `209.97.169.160`       | `b16-dominic.mak3r.dev`        |

> **Note:** Use the **IP address** for SSH connections. Use the **subdomain** for accessing your deployed application in the browser (HTTPS is handled automatically).

---

## 2. Connecting via SSH (Terminal)

### Step 1: Save the Private Key

Save the provided private key file (`sem2-final-project`) to your SSH directory:

- **macOS/Linux:** `~/.ssh/sem2-final-project`
- **Windows:** `C:\Users\<YourUsername>\.ssh\sem2-final-project`

### Step 2: Set File Permissions (Skip this if you are on Windows)

SSH requires that your private key file is not accessible by others. If the permissions are too open, SSH will refuse to use the key.

Run the following command to restrict the file permissions:

```bash
chmod 600 ~/.ssh/sem2-final-project
```

This sets the file so that **only you** (the owner) can read and write it. Without this, SSH will show a "permissions are too open" error and reject the key.

### Step 3: Connect to Your Server

Replace `<your-server-ip>` with your assigned IP address from the table above:

```bash
ssh -i ~/.ssh/sem2-final-project root@<your-server-ip>
```

**Example (for Shen Yang):**

```bash
ssh -i ~/.ssh/sem2-final-project root@188.166.229.255
```

When connecting for the first time, you will be asked:

```
Are you sure you want to continue connecting (yes/no)?
```

Type `yes` and press Enter.

---

## 3. Connecting via VSCode

### Step 1: Install the Remote - SSH Extension

1. Open VSCode.
2. Go to the Extensions sidebar (`Ctrl+Shift+X` or `Cmd+Shift+X` on macOS).
3. Search for **Remote - SSH** (by Microsoft).
4. Click **Install**.

### Step 2: Configure the SSH Connection

1. Press `Ctrl+Shift+P` (or `Cmd+Shift+P` on macOS) to open the Command Palette.
2. Type **Remote-SSH: Open SSH Configuration File** and select it.
3. Choose the configuration file (usually `~/.ssh/config` or `C:\Users\<YourUsername>\.ssh\config`).
4. Add the following entry (replace `<your-server-ip>` with your assigned IP):

```
Host my-server
    HostName <your-server-ip>
    User root
    IdentityFile ~/.ssh/sem2-final-project
```

**Example (for Shen Yang):**

```
Host my-server
    HostName 188.166.229.255
    User root
    IdentityFile ~/.ssh/sem2-final-project
```

5. Save the file.

### Step 3: Connect to the Server

1. Press `Ctrl+Shift+P` (or `Cmd+Shift+P` on macOS) to open the Command Palette.
2. Type **Remote-SSH: Connect to Host** and select it.
3. Select **my-server** from the list.
4. A new VSCode window will open. Select **Linux** when asked about the platform.
5. Wait for VSCode to set up the remote connection. Once connected, you can open folders and edit files on the server directly.

---

## 4. Installing Required Software

First, update the package list:

```bash
sudo apt update
```

### 4.1 Git

```bash
sudo apt install git -y
```

Verify:

```bash
git --version
```

### 4.2 Node.js (v24 LTS), npm, and npx

Install Node.js v24 from the NodeSource repository:

```bash
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt install nodejs -y
```

This installs Node.js, npm, and npx together.

Verify:

```bash
node -v
npm -v
npx -v
```

### 4.3 PM2 (Process Manager)

PM2 keeps your application running in the background and restarts it if it crashes.

```bash
sudo npm install -g pm2
```

### 4.4 Database — Install ONLY the one you need

> **Important:** Only install the database that your project uses. You do **not** need both.

#### Option A: MySQL

**Install MySQL:**

```bash
sudo apt install mysql-server -y
```

**Secure the installation:**

```bash
sudo mysql_secure_installation
```

You will be prompted with several questions:

- **VALIDATE PASSWORD component:** Press `Y` to enable, then select the password strength level (recommend `1` for MEDIUM).
- **Set root password:** Enter a strong password and remember it.
- **Remove anonymous users:** `Y`
- **Disallow root login remotely:** `Y`
- **Remove test database:** `Y`
- **Reload privilege tables:** `Y`

**Log in to MySQL:**

```bash
sudo mysql
```

**Create a database and user:**

```sql
CREATE DATABASE your_database_name;
CREATE USER 'your_username'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON your_database_name.* TO 'your_username'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

Replace `your_database_name`, `your_username`, and `your_password` with your own values.

#### Option B: MongoDB

**Install MongoDB:**

```bash
curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg --dearmor
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
sudo apt update
sudo apt install mongodb-org -y
```

**Start and enable MongoDB:**

```bash
sudo systemctl start mongod
sudo systemctl enable mongod
```

**Verify MongoDB is running:**

```bash
sudo systemctl status mongod
```

### 4.5 Nginx

```bash
sudo apt install nginx -y
```

**Start and enable Nginx:**

```bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

**Verify Nginx is running:**

Visit `https://<your-subdomain>` in your browser (e.g., `https://b16-shenyang.mak3r.dev`). You should see the Nginx welcome page.

---

## 5. Setting Up Your Project

### Step 1: Create the App Directory

```bash
mkdir ~/app
cd ~/app
```

### Step 2: Clone Your Repositories

Use `git clone` with a custom folder name to organize your project properly.

#### If you are doing NextJS (Fullstack):

```bash
git clone <your-nextjs-repo-url> nextjs
```

**Example:**

```bash
git clone https://github.com/your-username/your-nextjs-repo.git nextjs
```

This will clone your repository into a folder called `nextjs` inside `~/app`.

Your folder structure:

```
~/app/
  └── nextjs/
```

#### If you are doing React + Express (Fullstack):

```bash
git clone <your-react-repo-url> frontend
git clone <your-express-repo-url> backend
```

**Example:**

```bash
git clone https://github.com/your-username/your-react-repo.git frontend
git clone https://github.com/your-username/your-express-repo.git backend
```

Your folder structure:

```
~/app/
  ├── frontend/
  └── backend/
```

#### If you are doing Express Only (Backend):

```bash
git clone <your-express-repo-url> backend
```

**Example:**

```bash
git clone https://github.com/your-username/your-express-repo.git backend
```

Your folder structure:

```
~/app/
  └── backend/
```

---

## 6. Installing Dependencies

Navigate into each of your project folders and run `npm install`.

#### NextJS:

```bash
cd ~/app/nextjs
npm install
```

#### React + Express:

```bash
cd ~/app/frontend
npm install

cd ~/app/backend
npm install
```

#### Express Only:

```bash
cd ~/app/backend
npm install
```

---

## 7. Environment Variables (.env)

> **Important:** Your `.env` file is **not** included when you `git clone` (it is listed in `.gitignore`). You **must** create it manually on the server.

Refer to the `.env.example` file in your project repository for the required environment variables. Create your `.env` file in each project folder:

#### NextJS:

```bash
nano ~/app/nextjs/.env
```

#### React + Express:

Your React app may or may not need a `.env` file. Check your project. Your Express backend will need one:

```bash
nano ~/app/backend/.env
```

#### Express Only:

```bash
nano ~/app/backend/.env
```

Copy the variables from your `.env.example` and fill in the correct values for your server (e.g., database credentials, port numbers, etc.).

To save and exit `nano`, press `Ctrl+X`, then `Y`, then `Enter`.

---

## 8. Setting Up Nginx

Nginx acts as a **reverse proxy** — it receives incoming web traffic on port 80 and forwards it to your application.

### Step 1: Remove the Default Configuration

```bash
sudo rm /etc/nginx/sites-enabled/default
```

### Step 2: Create Your Nginx Configuration

#### NextJS:

```bash
sudo nano /etc/nginx/sites-available/nextjs
```

Paste the following:

```nginx
server {
    listen 80;
    server_name <your-subdomain>;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Replace `<your-subdomain>` with your assigned subdomain from the table above (e.g., `b16-shenyang.mak3r.dev`).

**Enable the configuration:**

```bash
sudo ln -s /etc/nginx/sites-available/nextjs /etc/nginx/sites-enabled/
```

#### React + Express:

```bash
sudo nano /etc/nginx/sites-available/myapp
```

Paste the following:

```nginx
server {
    listen 80;
    server_name <your-subdomain>;

    # Serve React static build files
    root /root/app/frontend/dist;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

Your Express backend runs separately on port `3000`. You can access it directly at `http://<your-server-ip>:3000`.

> **Note:** Make sure your Express app is configured to listen on port `3000` (check your `.env` or app configuration).

Replace `<your-subdomain>` with your assigned subdomain from the table above (e.g., `b16-shenyang.mak3r.dev`).

**Enable the configuration:**

```bash
sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/
```

> **Note:** Before this will work, you need to build your React app first. See the section below.

#### Express Only:

```bash
sudo nano /etc/nginx/sites-available/backend
```

Paste the following:

```nginx
server {
    listen 80;
    server_name <your-subdomain>;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Replace `<your-subdomain>` with your assigned subdomain from the table above (e.g., `b16-shenyang.mak3r.dev`).

**Enable the configuration:**

```bash
sudo ln -s /etc/nginx/sites-available/backend /etc/nginx/sites-enabled/
```

### Step 3: Test and Restart Nginx

Test the configuration for syntax errors:

```bash
sudo nginx -t
```

If the test passes, restart Nginx:

```bash
sudo systemctl restart nginx
```

---

## 9. Running Your Application with PM2

### Build Your React App (React + Express students only)

Before starting, you need to build your React frontend:

```bash
cd ~/app/frontend
npm run build
```

This creates the `dist` folder that Nginx will serve.

### Start Your Application

#### NextJS:

```bash
cd ~/app/nextjs
pm2 start npm --name "nextjs" -- start
```

#### React + Express:

Since React is served as static files by Nginx, you only need to start the Express backend:

```bash
cd ~/app/backend
pm2 start npm --name "backend" -- start
```

#### Express Only:

```bash
cd ~/app/backend
pm2 start npm --name "backend" -- start
```

### Save PM2 Process List

This ensures PM2 remembers your applications:

```bash
pm2 save
```

### Verify Your Application

Visit `https://<your-subdomain>` in your browser (e.g., `https://b16-shenyang.mak3r.dev`) to see your application running.

---

You're all set! If you run into any issues, reach out to your instructor for help.
