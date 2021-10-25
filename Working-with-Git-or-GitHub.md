This guide will run down all of the basics you will need to know about version control and to start contributing code to our git repository.

We will provide instructions on how to begin the version control journey using the GitHub Desktop app. You will learn how to install the necessary programs, clone repositories from our GitHub, branch when assigned to work on the project, and handle pull requests.

Feel free to use any program you are familiar with to interface with Git. You are not required to use Github Desktop or the command line. We are using it because it is the fastest way to get new people onboarded.

* * * * *

Basics
------

**Git vs GitHub**

**Git** is the open-source system for version control, and **GitHub** is the main website used to upload projects. **Repositories**, also known as **repos**, are basically project spaces.

For this guide, we will be using the **GitHub Desktop** app. The desktop app is a user-friendly way of pushing and pulling versions, while git via the command line allows for more flexibility because you are not bound to GitHub. Both work well for our purposes, so it's a matter of preference.

**Video Guide**\
This video goes through the steps of using GitHub Desktop: [GitHub Desktop 2.0 -- Easy Mode Version Control - Gamefromscratch](https://www.youtube.com/watch?v=S7f8qJscmRE " https://www.youtube.com/watch?v=S7f8qJscmRE")

* * * * *

Preparation
-----------

You need a **GitHub account** before moving forward. [Create your account here](https://github.com/join "https://github.com/join") then send your username/ email to one of the leads to receive an invitation to join our GitHub @ [https://github.com/regamexrlab](https://github.com/regamexrlab)

### Installation

1.  Go to [desktop.github.com](https://desktop.github.com/ "https://desktop.github.com/") and download the GitHub Desktop app. Make sure you download for the right OS.

![GitHub Desktop download screenshot](https://cdn.discordapp.com/attachments/850060517653086299/900894585893564467/GitHub_Desktop.png)

2.  Once you have installed GitHub Desktop, login to your account by navigating to File > Options > Accounts Tab > Sign in button next to [*GitHub.com*](http://github.com/ "http://GitHub.com").

* * * * *

Repositories
------------

There are several actions you can take for version control.

1.  **Create new repo**:  This creates a new project space on GitHub.

2.  **Clone a repo**: This copies over the project on GitHub into your local drive.

3.  **Add a local repo**: This copies over the local project folder onto GitHub Desktop.

For our purposes, we will be **cloning a repository**.
------

1.  Select File > Clone Repository, or use the keyboard shortcut Ctrl + Shift + O.

![Cloning repository in GitHub Desktop](https://cdn.discordapp.com/attachments/850060517653086299/900894829377110066/Clone_Repository.png)

2.  If you have the ReGame-XR workspace connected, you should see a repo list you can select. Set the local path to where you'd like the project to be saved locally. You can also use the URL to the repo, which you can find by going into a project's GitHub page and clicking the "*Code*" button. Alternatively, you can add *.git* after the page's URL (e.g. https://github.com/regamexrlab/Loom.git).

![Repositories on GitHub Desktop](https://cdn.discordapp.com/attachments/850060517653086299/900895126522568765/Repositories.png)
![Link of Repository](https://cdn.discordapp.com/attachments/850060517653086299/900895383704715384/Link_for_Repository.png)
* * * * *

Branching & Pull Requests
-------------------------

Different versions of the project are saved as **branches.** With these branches we can:

1.  **Pull origin:** Bring in the version from GitHub to local.

2.  **Push origin:** Upload local version to GitHub.

3.  **Merge branch**: Combine two versions of the project into one.

For our purpose, we will be learning how to **create a new branch, push,** and **merge**.
------

1.  Make sure you are on the right repo & branch.

![Right branch](https://cdn.discordapp.com/attachments/850060517653086299/900895864464224307/Right_Branch.png)

2.  To create a new branch, click on the drop-down menu > New branch. Create a new name for the branch, then click "Create branch."\
<sub>Note: If you are creating a new version for your Jira story, name the branch as the story number (e.g. AP-407) and create a branch based on "develop."</sub>

![Branch Name ](https://cdn.discordapp.com/attachments/850060517653086299/900896130253094922/Branch_Name.png)

3.  Once you've worked on your project, GitHub Desktop will notice the changes made in that folder. In order to check against the version on the GitHub server, click on the button "Fetch origin" next to the branch menu.

![Fetch Origin](https://cdn.discordapp.com/attachments/850060517653086299/900896337174855690/Fetch_Origin.png)

4.  This turns into either push or pull button when you have changes that can be pushed or pulled. Publish branch shows up when this is the first time you've made the branch and does the same thing as pushing.

![Push Origin ](https://cdn.discordapp.com/attachments/850060517653086299/900896599008481280/Push_Origin.png)
5.  Before you push your version, you should Commit your changes, which creates a local save point in your version. Write a summary and description of what was worked when committing. Once you have committed, click *Push origin*.

![Origin Notes](https://cdn.discordapp.com/attachments/850060517653086299/900896797239697478/Origin_Notes.png)

6\. If you've finished working and need your feature branch to be merged into the develop branch, then you NEED to make a **pull request**,which allows for you to discuss with your teammate of the changes you will be making. Click on the "create a pull request" will take you to the browser, where you can write down the details to what will be merged into the branch.

![Pull Request ](https://cdn.discordapp.com/attachments/850060517653086299/900897016002011196/PR.png)

7\. This will then take you to the open pull request (PR) page. Write down the details on what was worked on in this branch. PRs should have a reviewer that will look over your work before merging branches together. Add a reviewer on the right side before submitting the pull request.

![Pull Request on GitHub](https://cdn.discordapp.com/attachments/850060517653086299/900897227143274506/Pull_Request_GitHub.png)

Make sure to check you're requesting to merge into the correct branch. ReGame-XR PRs into the **Develop branch**, and uses the Main branch for publication.

8\. The final step is other team members reviewing and approving your PR. If all conflicts are resolved then click *Merge pull request.* After that, the icon should turn purple and your branch has been merged!

![Merged Request](https://cdn.discordapp.com/attachments/850060517653086299/900897594786607114/Merged.png)

✔️Now that you have an understanding of version control, head over to [Our Git Flow](https://github.com/regamexrlab/wiki/wiki/Our-Git-Flow) to learn about how ReGame-XR implements this process in our game dev cycle!

* * * * *

Additional Information:
-----------------------

[GitHub Desktop Documentation](https://docs.github.com/en/free-pro-team@latest/desktop "https://docs.github.com/en/free-pro-team@latest/desktop")--- Documentation for additional functions not covered by this guide. They also go through in-depth of actions written above, if you need more help.

[Resolving a merge conflict on GitHub](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/resolving-a-merge-conflict-on-github "https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/resolving-a-merge-conflict-on-github")--- Merging isn't always so smooth, and it's bound to have hiccups. Check out this documentation on basics of how to resolve merge conflicts on GitHub.

[*What is Git?*](https://www.youtube.com/watch?v=OqmSzXDrJBk "https://www.youtube.com/watch?v=OqmSzXDrJBk")---Classic questions. This is a great video that explains what version control is and its importance in software development.