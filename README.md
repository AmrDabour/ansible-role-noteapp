# Ansible Role: noteapp

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

An Ansible role to deploy a Note-Taking Web Application on AWS EC2 instances running Amazon Linux. This role installs and configures a Python Flask application with SQLite database for simple note management.

## Features

- 🚀 **Complete Flask Web Application**: Interactive note-taking interface with drag-and-drop functionality
- 💾 **SQLite Database**: Lightweight database for storing notes with timestamps
- 🔧 **Systemd Service**: Automatically starts the application as a system service
- 🔒 **Security Configuration**: Firewall setup and proper permissions
- 🧹 **Cleanup Tasks**: Complete removal functionality for clean uninstallation
- 📱 **Responsive Design**: Works on desktop and mobile devices

## Requirements

- **Ansible**: 2.9 or higher
- **Target OS**: Amazon Linux 2, RHEL/CentOS 7-9, Fedora
- **Python**: 3.6 or higher (installed automatically)
- **Privileges**: sudo/root access on target hosts

## Role Variables

### Application Configuration
```yaml
app_name: "note-taking-app"
app_dir: "/opt/note_app"
app_user: "ec2-user"
app_group: "ec2-user"
```

### Repository Configuration
```yaml
repo_url: "https://github.com/AmrDabour/ansible-project.git"
repo_branch: "master"
```

### Service Configuration
```yaml
service_name: "noteapp"
service_description: "Note Taking Web App"
app_port: 5000
```

### Python Configuration
```yaml
python_executable: "/usr/bin/python3"
pip_executable: "pip3"
```

### Security Configuration
```yaml
firewall_ports:
  - "5000/tcp"
  - "8080/tcp"
```

See `defaults/main.yml` for a complete list of configurable variables.

## Dependencies

None. This role is self-contained and will install all required dependencies.

## Example Playbook

### Basic Deployment
```yaml
---
- hosts: webservers
  become: yes
  roles:
    - noteapp
```

### Custom Configuration
```yaml
---
- hosts: webservers
  become: yes
  vars:
    app_port: 8080
    app_user: "myuser"
    service_name: "my-noteapp"
  roles:
    - noteapp
```

### Cleanup/Removal
```yaml
---
- hosts: webservers
  become: yes
  tasks:
    - name: Remove note-taking application
      include_role:
        name: noteapp
        tasks_from: cleanup
```

## Role Tasks

### Main Deployment (`tasks/main.yml`)
1. Updates system packages
2. Installs required packages (git, python3, pip, sqlite)
3. Creates application directory with proper permissions
4. Clones the application repository
5. Installs Python requirements (Flask, python-dotenv)
6. Sets up SQLite database with sample data
7. Creates and starts systemd service
8. Configures firewall rules

### Cleanup Tasks (`tasks/cleanup.yml`)
1. Stops and disables the application service
2. Removes systemd service file
3. Closes firewall ports
4. Removes application directory
5. Uninstalls application-specific packages
6. Cleans up Python cache files

## Example Inventory

```ini
[webservers]
web1 ansible_host=your-ec2-ip ansible_user=ec2-user

[webservers:vars]
ansible_ssh_private_key_file=path/to/your/key.pem
```

## Usage Examples

### Deploy the Application
```bash
ansible-playbook -i inventory deploy.yml
```

### Remove the Application
```bash
ansible-playbook -i inventory cleanup.yml
```

### Check Application Status
```bash
ansible webservers -m systemd -a "name=noteapp" -b
```

## Application Features

After deployment, the note-taking application provides:

- **Create Notes**: Add new notes with title, author, and content
- **View Notes**: Interactive cards showing all notes with timestamps
- **Edit Notes**: Modify existing notes
- **Delete Notes**: Remove unwanted notes
- **Search Functionality**: Find specific notes quickly
- **Drag & Drop**: Organize note cards on the screen
- **Responsive Design**: Works on all device sizes

## Accessing the Application

After successful deployment, access your application at:
```
http://your-server-ip:5000
```

## Directory Structure

```
noteapp/
├── defaults/
│   └── main.yml          # Default variables
├── files/
│   └── setup_database.sh # Database initialization script
├── meta/
│   └── main.yml          # Galaxy metadata
├── tasks/
│   ├── main.yml          # Main deployment tasks
│   └── cleanup.yml       # Cleanup/removal tasks
├── vars/
│   └── main.yml          # Role variables
└── README.md             # This file
```

## License

MIT

## Author Information

This role was created by [AmrDabour](https://github.com/AmrDabour) as part of a DevOps project for deploying web applications with Ansible.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## Support

For issues and questions:
- Create an issue in the [GitHub repository](https://github.com/AmrDabour/ansible-project)
- Check the application logs: `sudo journalctl -u noteapp -f`
- Verify service status: `sudo systemctl status noteapp`
