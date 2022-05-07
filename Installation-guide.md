## 🔨 Installation Guide

We recommend you to install cryptosploit in a **python virtual environment**, but you can also install cryptosploit on the main system.

<br>

### With python virtual environment

```sh
python -m venv venv
source venv/bin/activate
pip install git+https://github.com/SNESEAR/cryptosploit.git --upgrade
deactivate
```

Now you can use cryptosploit just with two commands.
```sh
source venv/bin/activate
cryptosploit
```

<br>

### On main system with sudo

```sh
sudo pip install git+https://github.com/SNESEAR/cryptosploit.git --upgrade
```

We use `sudo` to allow `setup.py` to add cryptosploit to `/usr/bin`.

<br>

### On main system

Alternatively, you can install cryptosploit without sudo and modify your $PATH.

```sh
pip install git+https://github.com/SNESEAR/cryptosploit.git --upgrade
echo "export PATH=$PATH:~/.local/bin" >> ~/.bashrc
```
