# Apache Web Server Lab

## Overview
This lab demonstrates how to deploy and manage a basic Apache web server on Linux:
- Installing Apache using apt
- Managing services with systemctl
- Verifying installation and functionality with curl
- Enabling the service to start on boot

## Steps Completed
1. Updated system packages (`sudo apt update && sudo apt upgrade -y`).
2. Installed Apache (`sudo apt install apache2 -y`).
3. Verified installation with `apache2 -v`.
4. Enabled and started Apache (`systemctl enable apache2`, `systemctl start apache2`).
5. Checked service status with `systemctl status apache2`.
6. Verified default web page response with `curl http://localhost`.

## Screenshots
![Apache install](apache-install-command.png)
![Apache version](apache2-version.png)
![Apache service status](apache2-status.png)
![Apache default web page](apache2-localhost.png)

## Key Takeaways
- Learned to install and configure Apache on Linux.
- Gained practice managing services with systemctl.
- Demonstrated ability to verify web server functionality.
- Built hands-on proof of Linux server administration skills.
