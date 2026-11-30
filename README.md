\# git-project



This is my first Git and DevOps mini project.



\## Project Overview



This beginner-friendly Git and DevOps project demonstrates how to create a local Git repository on Windows and push the same project to GitHub and a self-hosted Gitea server running on Ubuntu.



\## Technologies Used



\- Git

\- GitHub

\- Gitea

\- Ubuntu Linux

\- SSH

\- VMware

\- Windows



\## Project Structure



```text

git-project/

│

├── README.md

├── index.html

└── notes.txt

```



\## 1. Create the Project Folder



Created a project folder named `git-project` on Windows.



\## 2. Initialize the Git Repository



```bash

git init

```



\## 3. Check Repository Status



```bash

git status

```



\## 4. Add Project Files to Git



```bash

git add .

```



\## 5. Commit the Initial Project Files



```bash

git commit -m "Initial project commit"

```



\## 6. Rename the Default Branch to Main



```bash

git branch -M main

```



\## 7. Verify GitHub SSH Authentication



```bash

ssh -T git@github.com

```



\## 8. Connect the Local Repository to GitHub



```bash

git remote add origin git@github.com:YOUR-USERNAME/git-project.git

```



\## 9. Push the Project to GitHub



```bash

git push -u origin main

```



\## 10. Configure the Self-Hosted Gitea Server



Gitea was hosted on an Ubuntu virtual machine using VMware.



\- \*\*Server IP:\*\* `192.168.60.128`

\- \*\*Web Interface Port:\*\* `3000`

\- \*\*SSH Port:\*\* `22`



\*\*Gitea Web Interface:\*\*



http://192.168.60.128:3000



\## 11. Check the SSH Service and Listening Port



```bash

sudo ss -tlnp | grep ssh

```



\## 12. Verify Gitea SSH Configuration



```bash

sudo grep -E '^(SSH\_DOMAIN|SSH\_PORT|START\_SSH\_SERVER|SSH\_LISTEN\_PORT)' /etc/gitea/app.ini

```



\## 13. Connect the Local Repository to Gitea



```bash

git remote add gitea git@192.168.60.128:arshid/git-project.git

```



\## 14. Push the Project to Gitea



```bash

git push -u gitea main

```



\## 15. Verify GitHub and Gitea Remote Connections



```bash

git remote -v

```



\## 16. Update the Project Files



Added new content to `notes.txt`:



```bash

echo "Learning DevOps through practical projects." >> notes.txt

```



\## 17. Verify the Updated File



```bash

cat notes.txt

```



\## 18. Check and Commit the Updated Files



```bash

git status

git add .

git commit -m "Update project notes"

```



\## 19. Push Updates to GitHub



```bash

git push origin main

```



\## 20. Push Updates to Gitea



```bash

git push gitea main

```



\## Final Result



The same project was successfully hosted on two Git platforms:



\- \*\*GitHub:\*\* Online Git hosting platform.

\- \*\*Gitea:\*\* Self-hosted Git platform running on Ubuntu Linux.



Both platforms contain the same project files and updates.



\## Learning Outcomes



\- Understanding Git repository initialization.

\- Learning how to track and commit project files.

\- Working with GitHub and Gitea.

\- Configuring SSH authentication.

\- Managing multiple Git remotes.

\- Pushing project updates to multiple remote repositories.



\## Author



\*\*Jesbin Scaria\*\*



Git and DevOps Mini Project



\---



⭐ Thank you for visiting my project!

