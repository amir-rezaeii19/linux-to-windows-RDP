# Linux to Windows Remote Desktop (RDP)

A step-by-step guide to connect to a Windows computer from a Linux machine using Remote Desktop Protocol (RDP) and Remmina.

## 1. Introduction

RDP (Remote Desktop Protocol) is a network protocol that allows users to remotely access and control another computer through a graphical desktop environment.

In this project, we connect to a Windows computer from a Linux machine using Remmina.

## 2. Requirements

- Linux (Ubuntu / Lubuntu)
- Windows 10/11 Pro, Enterprise, or Education
- Network connectivity between both computers
- Remmina Remote Desktop Client

## 3. Linux Configuration

### Step 1: Update Package Lists

Open the Linux terminal and run:

```bash
sudo apt update
```

### Step 2: Install Remmina

Install Remmina and its RDP plugin:

```bash
sudo apt install remmina remmina-plugin-rdp -y
```

### Step 3: Verify Installation

Check the installed packages:

```bash
dpkg -l remmina remmina-plugin-rdp
```

Both packages should appear with the `ii` status, indicating that they are installed.

![Install Remmina](01-install-remmina-on-linux.png)

## 4. Windows Configuration

### Step 1: Enable Remote Desktop

On the Windows computer:

1. Open Settings.
2. Go to System.
3. Select Remote Desktop.
4. Enable Remote Desktop.
5. Confirm the activation.

![Enable Remote Desktop](02-enable-remote-desktop.png)

### Step 2: Find Windows IP Address

Open Command Prompt and run:

```cmd
ipconfig
```

Find the IPv4 Address of the active network adapter.

This IP address will be used to connect from Linux.

![Windows IP Address](03-find-windows-ip-address.png)

### Step 3: Check User Permissions

Make sure the Windows account is allowed to connect through Remote Desktop.

The account must have a password.

## 5. Establishing the RDP Connection

### Step 1: Configure Remmina

Open Remmina and create a new connection.

Configure the following settings:

| Setting | Value |
|---|---|
| Name | Windows Remote Desktop |
| Protocol | RDP |
| Server | Windows IP Address |
| Username | Windows Username |
| Password | Windows Password |
| Port | 3389 |

![Remmina Configuration](04-configure-remmina-connection.png)

### Step 2: Connect to Windows

Save the connection and click Connect.

If everything is configured correctly, the Windows desktop will appear inside the Remmina window.

![Successful RDP Connection](05-successful-rdp-connection.png)

## 6. Network Requirements

RDP uses the following default port:

| Protocol | Port |
|---|---|
| TCP | 3389 |

Both computers must have network connectivity.

Windows Firewall must allow Remote Desktop connections.

## 7. Security Notes

- Use strong passwords for Windows accounts.
- Keep Network Level Authentication (NLA) enabled.
- Avoid exposing RDP directly to the public internet.
- Only allow connections from trusted networks.
- Never share passwords or sensitive information.

## 8. Conclusion

In this project, we learned how to establish a remote desktop connection from Linux to Windows using RDP and Remmina.

We configured Remote Desktop on Windows, installed Remmina on Linux, and accessed the Windows desktop remotely.
