This page walks you through the typical GitHub workflow for contributing to this project:
1. **Fork the repository**
2. **Create a feature branch**
3. **Make and test your changes**
4. **Open a Pull Request (PR)**
5. **Link your PR to an issue**

## Prerequisites 
Before you start: 
* Complete the required setup for your [development environment](https://github.com/druidengine/druid/wiki/Developer-Environment).
* Complete the required setup for [connecting to GitHub with SSH](https://github.com/druidengine/druid/wiki/Connecting-to-GitHub-with-SSH).

## Fork the repository
1. Go to the GitHub page of [druid](https://github.com/druidengine/druid).
2. Click the **`Fork`** button in the top-right corner to create a new fork.
<img alt="image" src="https://github.com/user-attachments/assets/61a07376-bade-4538-ba26-9c1d72c0efd6" />

3. Next, click the **`Owner`** button to create the destination of the new fork. Select your username as the destination.
<img alt="image" src="https://github.com/user-attachments/assets/bbf66d36-deaa-4e3d-be9d-fff94adbbceb" />

4. Finally, click the **`Create fork`** button at the bottom-right corner to create the new fork. GitHub will create a copy of the druid repo at `https://github.com/<your-username>/druid`
<img alt="image" src="https://github.com/user-attachments/assets/4ff2013a-d9c3-4f65-bd74-c6fbccb8f81b" />

5. Ensure the creation of the fork was successful. Check that the top-left corner has **`your-username / druid`**.
<img alt="image" src="https://github.com/user-attachments/assets/81932a52-9d27-4b9f-b0e1-4e9e0c9937c6" />

## Clone your fork
From your machine, open BASH/Powershell:
1. Clone your fork.
```bash
git clone https://github.com/<your-username>/druid.git
```
<img alt="image" src="https://github.com/user-attachments/assets/914633a1-3ab7-4e82-b0f3-397201e61ccf" />

2. Change directories into your fork.
```bash
cd druid
```
<img alt="image" src="https://github.com/user-attachments/assets/9b3eeebb-bdb7-40b7-9a59-fd900fa22e5c" />

## Add the upstream remote
This allows you to pull in updates from the original repository.





