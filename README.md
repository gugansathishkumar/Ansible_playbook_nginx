# Ansible_playbook_nginx
# 🚀 Ansible Nginx Deployment on Ubuntu

## 📌 Project Overview
This project automates the installation and configuration of the Nginx web server on an Ubuntu AWS EC2 instance using Ansible.

## 📖 Features
- Install Nginx
- Update apt package cache
- Start the Nginx service
- Enable Nginx to start on boot
- Verify that the Nginx service is running

## 🛠️ Technologies Used
- Ansible
- AWS EC2
- Ubuntu 24.04 LTS
- Nginx
- SSH
- Git & GitHub

## 📂 Project Structure

```
ansible_first_my_playbook/
├── inventory
├── ansible.cfg
├── nginx.yml
└── README.md
```

## ⚙️ Prerequisites

- Ubuntu Ansible Control Node
- Ubuntu Managed Node
- Passwordless SSH authentication configured
- Ansible installed

## ▶️ Run the Playbook

Clone the repository:

```bash
git clone https://github.com/gugansathishkumar/Ansible_playbook_nginx.git
cd Ansible_playbook_nginx
```

Run the playbook:

```bash
ansible-playbook -i inventory nginx.yml
```

## ✅ Verify Nginx

Check the service:

```bash
systemctl status nginx
```

Or from the Ansible control node:

```bash
ansible -i inventory web -m shell -a "systemctl is-active nginx"
```

Expected output:

```
active
```

## 📸 Output

After running the playbook:

- Nginx is installed successfully.
- The service is started automatically.
- Nginx is enabled on system boot.
- The server is accessible on port **80**.

## 👨‍💻 Author

**Gugan Sathish Kumar**

- GitHub: https://github.com/gugansathishkumar

## 📄 License

This project is for learning and educational purposes.
