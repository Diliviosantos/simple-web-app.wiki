Defining a github actions workflow 
What I have done

Created a new file called ci.yml in a directory called .github/workflows in my GitHub repository.
This file defines a GitHub Actions workflow. ( I will expound on this later)
I added the file to version control by committing it to my local repository. ( I will expound on this later)
I then pushed those changes to my GitHub repository. ( I will expound on this later)
How i've done it:

I created a new file called ci.yml using a code editor or text editor.
I used the Git command git add to add the new file to the staging area.
I used the Git command git commit to commit the changes to my local repository.
I used the Git command git push to push those changes to my GitHub repository.
What happens now:

The ci.yml file is now visible in my GitHub repository under the .github/workflows directory in the main branch.
The GitHub Actions workflow defined in ci.yml will be triggered when I push future changes to your repository, or based on the events I've defined in the file.


Here’s a more detailed explanation of the three above mentioned points:

1. This file defines a GitHub Actions workflow.
GitHub Actions: This is a CI/CD (Continuous Integration/Continuous Deployment) tool built into GitHub that allows you to automate tasks in your software development lifecycle, such as testing code, building applications, and deploying them to different environments.
Workflow: A workflow is a set of instructions that specify what actions should be taken when certain events occur in your GitHub repository (like a push or pull request).
ci.yml File: By creating the ci.yml file, I’ve defined a specific workflow for my project. This file typically includes configuration details such as:
The events that trigger the workflow (e.g., pushes, pull requests).
The steps to be executed when the workflow runs, which could include running tests, linting code, building my project, etc.
Overall, this file acts as a blueprint, detailing how GitHub should behave when specific activities happen in the repository.

2. I added the file to version control by committing it to my local repository.
Version Control: This is a system that records changes to your files over time so that you can recall specific versions later. Git is a widely used version control system.
Staging and Committing: When you create or modify files, you first stage them using git add, which prepares them to be committed. The git commit command is then used to record the snapshot of your changes in the Git history.
The commit includes a message that summarizes the changes you made, helping others (and yourself in the future) understand the reason for the changes.
By committing the ci.yml file, I have effectively saved its current state in the history of the repository, which means you can revert to this version later if needed, or see which changes were made over time.

3. I then pushed those changes to my GitHub repository.
Remote Repository: This is the version of your project that is hosted on GitHub (or another platform). It is where all collaborators can access the latest version of the code.
Pushing Changes: The git push command is used to transfer your commits from your local repository to the remote repository on GitHub.
When you push, you send your committed changes (like the newly created ci.yml file) to a specific branch on the GitHub server (in this case, the main branch).
Once pushed, your changes, including the new workflow definition, become part of the project's history in the remote repository and are visible to anyone who has access to it. This also means that GitHub will now recognize and be able to run the workflow defined in the ci.yml file whenever the specified triggers occur.
