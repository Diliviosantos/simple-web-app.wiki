Welcome to the simple-web-app wiki!

I started this project because I was curious if the knowledge that I gained would be applicable in practical state. 
I started this project by creating a new respitory in github. 
I chose a MIT license The MIT License is a permissive free software license named after the Massachusetts Institute of Technology (MIT). It is one of the most popular open-source licenses and is known for its simplicity and permissiveness. 

I also initialized the respitory with a readme.md file.  A README.md file is a crucial component of any open-source project or repository, serving as the primary source of information for users, contributors, and maintainers. Its primary purpose is to provide an overview of the project, its purpose, how to use it, and other essential details.

Once I created the  respitory I made sure to clone it locally on my computer using the following command: git clone https://github.com/Diliviosantos/simple-web-app.git. I made use of windows powershell for this project. 

Once the respitory was cloned locaaly I made a html file in vs code. I added a simple script to that file. 
I added the html file to my git directory. 

After that was done I did the steps to add it in my official respitory see the steps below: 

git add htmlwebapp.txt

What it does: This command adds changes from the specified file (or files) to the staging area (also called the index). The staging area is a temporary space where you prepare a snapshot of your changes before committing them

git commit -m htmlwebapp.txt

What it does: This command creates a new commit that includes the changes you've staged. Each commit requires a commit message, which describes the changes made (for future reference). This message should be concise but informative.

When I tried to commit the file. I received a notification that git was not familiar with me yet.
I therefore had to configure. I did this by using the commands : git config --global user.email myemail
And after 
git config --global user.name Diliviosantos 

Once this was done , and the html file was commited properly. 
There was only one step left, and that was pushing the file. 
I pushed the file by giving the following command : git push -u origin main 






