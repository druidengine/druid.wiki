There is a GitHub page for [connecting to GitHub with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh); however, this wiki page simplifies the process. If you want more information, please click the link.

# Prerequisites 
Before you start:
* Complete the required setup for your [development environment](https://github.com/druidengine/druid/wiki/Developer-Environment).

# Create an SSH key for your account
Open a shell and run:
```bash
ssh-keygen -t ed25519 -C "your_personal_email@example.com" -f ~/.ssh/id_ed25519_druid
```
<img alt="image" src="https://github.com/user-attachments/assets/ba3abd46-a623-4557-87c1-60501c521745" />

When prompted to enter a passphrase for the key, press `enter`. Verify the key was generated successfully by running:
```bash
find ~/.ssh/id_ed25519_druid ~/.ssh/id_ed25519_druid.pub
```
<img alt="image" src="https://github.com/user-attachments/assets/2d08a154-0b90-4c86-8342-46a3705c8ced" />

# Add the Keys to Your SSH Agent
macOS:
```bash
eval "$(ssh-agent -s)" ssh-add ~/.ssh/id_ed25519_druid
```
<img alt="image" src="https://github.com/user-attachments/assets/6617f244-de4f-4ad5-979b-edaadf7c31c5" />

Windows Git Bash:
```bash
eval $(ssh-agent -s) ssh-add ~/.ssh/id_ed25519_druid
```

Linux:
```bash
ssh-add ~/.ssh/id_ed25519_druid
```

# Add the Public Keys to GitHub
Copy the contents of the public key:
```bash
cat ~/.ssh/id_ed25519_druid
```
<img alt="image" src="https://github.com/user-attachments/assets/eef95953-13bd-4d20-9492-5d81b443f264" />

On the top right corner of GitHub, go to:

Profile -> Settings -> SSH and GPG keys -> New SSH Key
<img alt="image" src="https://github.com/user-attachments/assets/a7635e4a-e599-4712-8c22-50723d36deb0" />











