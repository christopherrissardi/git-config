<div align="center">

# ⚙️ Git Config & SSH Setup

**Interactive Bash automation script to configure Git identity, productivity aliases, and `ed25519` SSH keys for GitHub on Debian/Ubuntu.**

[![Language: Bash](https://img.shields.io/badge/Language-Bash-121011?style=for-the-badge&logo=gnu-bash&logoColor=white)](https://www.gnu.org/software/bash/)
[![Platform: Debian / Ubuntu](https://img.shields.io/badge/Platform-Debian%20%2F%20Ubuntu-A81D33?style=for-the-badge&logo=debian&logoColor=white)](https://www.debian.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

[Overview](#-overview) • [Features](#-features) • [Prerequisites](#-prerequisites) • [Usage](#-usage) • [License](#-license)

</div>

---

## 📖 Overview

**Git Config** (`git-setup.sh`) eliminates manual post-install setup on fresh Debian/Ubuntu machines or WSL environments. In a single interactive run, it installs Git if needed, validates your GitHub username and email, applies global Git preferences and aliases, generates a modern `ed25519` SSH key pair, and persists `ssh-agent` in `~/.bashrc`.

---

## ✨ Features

| Feature | Description |
| :--- | :--- |
| **💬 Interactive Validation** | Prompts for your GitHub username and email with non-empty input validation |
| **📦 Auto-Installation** | Checks if `git` is installed and installs it automatically via `apt` if missing |
| **🎨 Global Git Defaults** | Configures `user.name`, `user.email`, colored terminal output, and `nano` as default editor |
| **⚡ Productivity Aliases** | Sets up convenient global Git shortcuts for faster daily workflows |
| **🔐 `ed25519` SSH Keygen** | Generates a secure `~/.ssh/id_ed25519` key pair (skipping if one already exists) |
| **🔄 Persistent `ssh-agent`** | Configures `~/.bashrc` to keep your SSH agent active across terminal sessions |

---

## 📂 Project Structure

```text
git-config/
├── git-setup.sh    # Interactive Git & SSH setup script
├── LICENSE         # MIT License
└── README.md       # Project documentation
```

---

## 🛠️ Prerequisites

- A **Debian / Ubuntu** based Linux distribution (or WSL2 Ubuntu)
- `sudo` privileges (only needed if `git` is not yet installed)

---

## 🚀 Usage

### 1. Clone or download the script
```bash
git clone https://github.com/christopherrissardi/git-config.git
cd git-config
```

### 2. Make it executable
```bash
chmod +x git-setup.sh
```

### 3. Run the interactive setup
```bash
./git-setup.sh
```

### 4. Add your public key to GitHub
After the script completes, copy the printed public key (`~/.ssh/id_ed25519.pub`) and add it under **GitHub → Settings → SSH and GPG keys**.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

<div align="center">

Made with ☕ by [**Christopher Rissardi**](https://github.com/christopherrissardi)

</div>