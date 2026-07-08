Danao EC2 Web Server 🚀
Live Demo: http://3.1.202.177

Project Overview
Deployed a static website on AWS EC2 as part of my cloud engineering learning path. This project demonstrates core AWS, Linux, and networking skills.

Tech Stack
Cloud: AWS EC2 t2.micro, Amazon Linux 2023, ap-southeast-1
Web Server: Nginx
Networking: Security Groups, Public IPv4
OS/Tools: Linux, SSH, yum, systemctl, bash
What I Did
Launched EC2 instance and configured Security Groups for SSH + HTTP
Connected via SSH using key-pair authentication
Installed nginx with yum install nginx -y
Started nginx and enabled it on boot with systemctl
Deployed HTML to /usr/share/nginx/html/index.html
Debugged connectivity: resolved Public IP changes and firewall rules
Screenshot
      Screenshot [Upload your screenshot next]
Future Improvements
 Attach Elastic IP for static address
 Add custom domain + HTTPS with Let's Encrypt
 CI/CD auto-deploy with GitHub Actions
