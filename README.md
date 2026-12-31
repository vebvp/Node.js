# Node.js Application – Jenkins Deployment

A simple Node.js application built using Express.js to practise application deployment using Jenkins, PM2, Nginx and AWS EC2.

## Technologies Used

- Node.js
- Express.js
- npm
- PM2
- Nginx
- Jenkins
- AWS EC2 (Ubuntu)

## Project Structure

```text
node-app/
│
├── package.json
├── index.js
└── README.md
```

## Application Features

- Simple Express.js web application.
- Runs on port 3000 by default.
- Home route to display a welcome message.
- Health check endpoint to verify application status.
- PM2 for background process management.
- Nginx as a reverse proxy.

## Installation

### 1. Clone Repository

```bash
git clone https://github.com/vebvp/Node.js.git
```

### 2. Navigate to Project

```bash
cd node-app
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start Application

```bash
npm start
```

## Run Application Using PM2

```bash
pm2 start index.js --name node-app
```

Check application status:

```bash
pm2 list
```

Restart application:

```bash
pm2 restart node-app
```

View application logs:

```bash
pm2 logs node-app
```

## Application Endpoints

| Endpoint | Description |
|---|---|
| `/` | Displays welcome message |
| `/health` | Checks application health |

## Nginx Reverse Proxy

Nginx forwards incoming HTTP requests to the Node.js application running on port 3000.

```nginx
location / {
    proxy_pass http://localhost:3000;
}
```

## Project Objective

The main objective of this project is to understand how to:

- Deploy Node.js applications on AWS EC2.
- Manage application processes using PM2.
- Configure Nginx as a reverse proxy.
- Automate application deployment using Jenkins CI/CD.

---

**Project Status:** In Progress 🚀
