Here is your professionally structured **GitHub README.md** showing that you implemented and deployed the full MEAN Stack project on AWS.

You can copy this directly into your `README.md` file.

---

# MEAN Stack Deployment on Ubuntu (AWS EC2)

## 📌 Project Overview

This project demonstrates the deployment of a full **MEAN Stack** application on an Ubuntu Server hosted on AWS EC2.

The MEAN stack consists of:

* **MongoDB** – Document-based NoSQL database
* **Express.js** – Backend web application framework
* **AngularJS** – Frontend framework
* **Node.js** – JavaScript runtime environment

In this project, I deployed a Book Management Web Application that allows users to:

* Add books
* View books
* Delete books

The application was hosted on an Ubuntu 24.04 LTS server running on **Amazon Web Services (AWS)** using an EC2 instance.

---

## 🏗 Architecture Overview

Client (Browser)
⬇
AngularJS Frontend
⬇
Express + Node.js Backend
⬇
MongoDB Database

The application runs on **Port 3300**, which was opened in the AWS EC2 Security Group.

---

# 🚀 Deployment Steps

## Step 1 – Launch Ubuntu EC2 Instance

* Created an EC2 instance (t2.micro – Free Tier eligible)
* Installed Ubuntu Server 24.04 LTS
* Configured Security Group to allow:

  * SSH (Port 22)
  * Custom TCP (Port 3300)

---
![](images/ec2.png)
![](images/ssh.png)
## Step 2 – Install Node.js

Updated and upgraded Ubuntu:

```bash
sudo apt update
sudo apt upgrade
```
![](images/update.png)
Installed Node.js 18:

```bash
curl -sL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
```
![](images/deb.png)
![](images/node.png)

Verified installation:

```bash
node -v
npm -v
```
![](images/nmp.png)
---

## Step 3 – Install and Configure MongoDB

Installed MongoDB 7.0:

```bash

curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.as
   sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg \
   --dearmor


   echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/erver-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse"ee /etc/apt/sources.list.d/mongodb-org-7.0.list
deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https:/godb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse


sudo apt update -y


sudo apt-get install -y mongodb-org
```

![](images/three.png)

Started MongoDB service:

```bash
sudo service mongodb start
sudo systemctl status mongodb
```
![](images/update.png)


```
sudo npm install body-parser -y
```
![](images/body-parser.png)
---

Create project Directory
```bash
mkdir Books && cd Books

npm init
```
![](images/book.png)

create a file in the book directory named
```bash
vi server.js
```
![](images/server.js.png)
## Step 4 – Backend Setup (Express + Mongoose)

Installed dependencies:

```bash
sudo npm install express mongoose 
```

### 📁 Project Structure

```
Books/
│
├── server.js
├── apps/
│   ├── routes.js
│   └── models/
│       └── book.js
└── public/
    ├── index.html
    └── script.js
```

### Backend Features Implemented

* REST API Endpoints:

  * `GET /book` – Fetch all books
  * `POST /book` – Add new book
  * `DELETE /book/:isbn` – Delete book by ISBN

* Implemented schema validation using Mongoose

* Connected Express server to MongoDB

* Configured static file serving for frontend

Server runs on:

```
http://localhost:3300
```

---

## Step 5 – Frontend Setup (AngularJS)

Created:

* `public/index.html`
* `public/script.js`

### Frontend Features

* AngularJS Controller
* Form validation
* Dynamic table rendering
* Real-time data refresh
* HTTP communication with backend using `$http`

Users can:

* Add a new book
* View all books
* Delete a book

---

## ▶ Running the Application

Start the server:

```bash
node server.js
```

Test locally:

```bash
curl -s http://localhost:3300
```

Access from browser:

```
http://<Public-IP>:3300
```

To retrieve public IP:

```bash
curl -s http://169.254.169.254/latest/meta-data/public-ipv4
```

---

# 🔐 AWS Configuration

* Opened TCP Port 3300 in Security Group
* Used EC2 metadata service to retrieve public IP
* Verified inbound rules allowed external access

---

# 🛠 Technologies Used

* Ubuntu 24.04 LTS
* AWS EC2
* Node.js
* Express.js
* MongoDB
* Mongoose
* AngularJS
* HTML5
* CSS3
* JavaScript

---

# 📷 Application Features

✔ Add new book
✔ View all books
✔ Delete books
✔ Schema validation
✔ RESTful API
✔ Cloud deployment

---

# 🎯 Learning Outcomes

Through this project, I gained hands-on experience with:

* Deploying MEAN stack applications in the cloud
* Configuring Ubuntu servers
* Managing MongoDB services
* Building REST APIs with Express
* Creating dynamic frontend with AngularJS
* Opening and managing AWS Security Groups
* Understanding full-stack request lifecycle

---



