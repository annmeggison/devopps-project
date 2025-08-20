





```markdown
# React App Deployment on AWS EC2 with Nginx

This project demonstrates how I deployed a simple React application on an **Ubuntu EC2 instance** using **Nginx** as the web server.

---

## 🚀 Project Info
- **App Name:** React Deployment Project
- **Deployed by:** Anna Meggison
- **Date:** 20/08/2025

The app displays:
```

Welcome to my React App
deployed by Anna Meggison
20/08/2025

````

---

## 🛠️ Steps I Followed

### 1. Launch EC2 Instance
- Ubuntu 22.04
- Security Group:
  - Allow SSH (22) from my IP
  - Allow HTTP (80) from anywhere
  - (Optional) Allow HTTPS (443)

### 2. Connect to EC2
```bash
ssh -i "ann-linux.pem" ubuntu@<EC2-Public-IP>
````

### 3. Install Dependencies

```bash
sudo apt update
sudo apt install -y nodejs npm git nginx
```

### 4. Create React App

```bash
npx create-react-app devopps-project
cd devopps-project
```

### 5. Edit `App.js`

```jsx
function App() {
  return (
    <div className="App">
      <h1>Welcome to my React App</h1>
      <h2>deployed by Anna Meggison</h2>
      <p>20/08/2025</p>
    </div>
  );
}
```

### 6. Build the App

```bash
npm run build
```

### 7. Deploy with Nginx

```bash
sudo rm -rf /var/www/html/*
sudo cp -r build/* /var/www/html/
sudo systemctl restart nginx
```

### 8. Access in Browser

```
http://<EC2-Public-IP>
```

---

## ✅ Result

The app is live and shows:

```
Welcome to my React App
deployed by Anna Meggison
20/08/2025
```

---

## 🔮 Next Steps

* Add **HTTPS (SSL)** with Let's Encrypt
* Set up **CI/CD pipeline** for automatic deployment


