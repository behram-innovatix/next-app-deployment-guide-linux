# Next.js Deployment Guide – Ubuntu Headless Server

This guide explains how to deploy a **Next.js application** on a headless Ubuntu server using **NVM, Node.js, and PM2**, without requiring Nginx or Apache (for cases where a reverse proxy like HAProxy is used).

---

## Prerequisites

- Ubuntu 20.04+ server with SSH access
- Git installed on the server
- Domain/subdomain for routing (if using HAProxy or reverse proxy)
- Basic knowledge of terminal commands

---

## 1. Connect to the Server

```bash
ssh username@server-ip
```

## 2. Install NVM (Node Version Manager)
NVM helps manage Node.js versions.
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```
```bash
source ~/.bashrc

// Check installation:
nvm --version
```

## 3. Install Node.js
Install the Node.js version your Next.js app requires (e.g., 20.x):
```bash
nvm install 20
nvm use 20
nvm alias default 20
```
```bash
// verify the installation:
node -v
npm -v
```

4. Prepare the App Directory
Navigate to the deployment directory:
```bash
cd /var/www/html/app
```

Clone your Next.js repository:

```bash
git clone https://github.com/yourusername/your-nextjs-repo.git nextApp
cd nextApp
```

## 5. Install Dependencies using NPM
```bash
npm install
```

## 6. Environment Variables Setup
Create a .env file in the root of your Next.js app:
```bash
nano .env

NEXT_PUBLIC_API_URL=https://api.example.com
PORT=3000
```

### 7. Build the Next.js App using npm
```bash
npm run build
```

## 8. Install and setup a PM2 (Process Manager 2) service
The PM2 service will make sure that the app should always run in the background even if the server crashes or rebooted:
```bash
npm install -g pm2

// now write a small script to configure the port and name for the process manager for the nextjs app
PORT=3000 pm2 start npm --name "myNextApp" -- start
```
Check the status of the pm2 that just ran:
```bash
pm2 ls
```

## 9. Enable PM2 to Start on Server Boot
This ensures your Next.js app automatically starts after a server reboot.
```bash
pm2 startup
pm2 save
```

## 10. Test the App using curl
You should see an output your Next.js homepage or JSON response if API routes exist.
```bash
curl http://localhost:3000
```

11. Update Deployment
When when updating the production code with latest changes:
```bash
cd /var/www/html/nextApp
git pull
npm install
npm run build
pm2 restart myNextApp
```

13. Security Recommendations

Do not expose the internal port (e.g., 3000) directly to the public.
Use a reverse proxy (HAProxy or Nginx) for routing and SSL termination.
Keep Node.js and PM2 up to date:
```bash
npm install pm2@latest -g
pm2 update
```

14. Optional: Clean Rebuild
If something breaks, rebuild:
```bash
rm -rf .next node_modules // will remove the next js app node_modules directory
npm install
npm run build // this will rebuild the node_modules direcotry with the required dependencies
pm2 restart myNextApp // this will start the app with the specified next app process manager name
```

## 15. To redirect public trafic to the next js app without exposing the port of the application
The below information will be used to display the application to the public as " app.example.com " but not " 127.0.0.1:3000 ".
```bash
PM2 App Name: myNextApp
Internal Backend: 127.0.0.1:3000
Domain/Subdomain: app.example.com
```
