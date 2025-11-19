There is a GitHub page for [connecting to GitHub with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh); however, this wiki page simplifies the process. If you want more information, please click the link.

# Prerequisites 
Before you start:
* Complete the required setup for your [development environment](https://github.com/druidengine/druid/wiki/Developer-Environment).

# Windows

# Linux/MacOS
## Create an SSH key for your account
Open a shell and run:
```bash
ssh-keygen -t ed25519 -C "your_personal_email@example.com" -f ~/.ssh/id_ed25519_druid
```
<img alt="image" src="https://github.com/user-attachments/assets/e872fb17-6e68-4e2e-b318-268f358b0bbe" />
Verify the key was generated successfully by running:





