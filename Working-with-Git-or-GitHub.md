#### This guide will run down all of the basics you will need to know about version control and to start contributing code to our git repository.

#### We will provide instructions on how to begin the version control journey using the GitHub Desktop app. You will learn how to install the necessary programs, clone repositories from our GitHub, branch when assigned to work on the project, and handle pull requests.

#### Feel free to use any program you are familiar with to interface with Git. You are not required to use Github Desktop or the command line. We are using it because it is the fastest way to get new people onboarded.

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

You need a **GitHub account** before moving forward. [Create your account here](https://github.com/join "https://github.com/join") then send your username/ email to one of the leads to receive an invitation to join our GitHub @ [![](https://github.com/fluidicon.png)powerofneurogaming](https://github.com/powerofneurogaming/).

### Installation

1.  Go to [desktop.github.com](https://desktop.github.com/ "https://desktop.github.com/") and download the GitHub Desktop app. Make sure you download for the right OS.

    ![](blob:https://pong.atlassian.net/31185e12-7754-46d5-a7c6-f342af4675a7#media-blob-url=true&id=b4a4c735-848f-47ed-8365-6612aedbc4cd&collection=contentId-868384769&contextId=868384769&mimeType=image%2Fpng&name=image-20210104-212224.png&size=69717&width=624&height=332&alt=)

2.  Once you have installed GitHub Desktop, login to your account by navigating to File > Options > Accounts Tab > Sign in button next to [*GitHub.com*](http://github.com/ "http://GitHub.com").

* * * * *

Repositories
------------

There are several actions you can take for version control.

1.  **Create new repo**:  This creates a new project space on GitHub.

2.  **Clone a repo**: This copies over the project on GitHub into your local drive.

3.  **Add a local repo**: This copies over the local project folder onto GitHub Desktop.

For our purposes, we will be **cloning a repository**.

1.  Select File > Clone Repository, or using the keyboard shortcut Ctrl + Shift + O.

    ![](blob:https://pong.atlassian.net/5dadc532-b2c3-43cb-b7af-2353dc2e71d3#media-blob-url=true&id=1b8ae8f3-0128-416b-a62c-a55ce9938179&collection=contentId-868384769&contextId=868384769&mimeType=image%2Fpng&name=image-20210104-220110.png&size=8202&width=245&height=215&alt=)

2.  If you have the PoNG workspace connected, you should see a repo list you can select. Set the local path to where you'd like the project to be saved locally. You can also use the URL to the repo, which you can find by going into a project's GitHub page and clicking the "*Code*" button. Alternatively, you can add *.git* after the page's URL (e.g. https://github.com/powerofneurogaming/SandTrap.git).

![](blob:https://pong.atlassian.net/c46484de-1bea-4862-890f-fca021ecd26c#media-blob-url=true&id=7fe967bd-7f6a-4e4f-8018-ecf4a9b08f0f&collection=contentId-868384769&contextId=868384769&mimeType=image%2Fpng&name=image-20210108-012601.png&size=22411&width=489&height=473&alt=)

![](blob:https://pong.atlassian.net/e434c7fa-7fe5-43e3-9697-a80dd07edb77#media-blob-url=true&id=d5cdc00d-2ce6-42e0-b6cc-f48f61a2982c&collection=contentId-868384769&contextId=868384769&mimeType=image%2Fpng&name=image-20210108-012354.png&size=64692&width=932&height=471&alt=)

* * * * *

Branching & Pull Requests
-------------------------

Different versions of the project are saved as **branches.** With these branches we can:

1.  **Pull origin:** Bring in the version from GitHub to local.

2.  **Push origin:** Upload local version to GitHub.

3.  **Merge branch**: Combine two versions of the project into one.

For our purpose, we will be learning how to **create a new branch, push,** and **merge**.

1.  Make sure you are on the right repo & branch.

    ![](blob:https://pong.atlassian.net/eab37bce-b15a-413b-9b5b-7aee36c133e5#media-blob-url=true&id=105ae5a2-c96c-42c1-8fcd-63f20f66fab8&collection=contentId-868384769&contextId=868384769&mimeType=image%2Fpng&name=image-20210104-213350.png&size=7032&width=380&height=38&alt=)

2.  To create a new branch, click on the drop-down menu > New branch. Create a new name for the branch, then click "Create branch."\
    ~Note: If you are creating a new version for your Jira story, name the branch as the story number (e.g. AP-407) and create a branch based on "develop."~

    ![](blob:https://pong.atlassian.net/da9b7169-b91e-47eb-a003-1d6773035eed#media-blob-url=true&id=ad70924c-9698-4176-a1b5-200d80541309&collection=contentId-868384769&contextId=868384769&mimeType=image%2Fpng&name=image-20210104-213503.png&size=74228&width=624&height=334&alt=)

3.  Once you've worked on your project, GitHub Desktop will notice the changes made in that folder. In order to check against the version on the GitHub server, click on the button "Fetch origin" next to the branch menu.

    ![](blob:https://pong.atlassian.net/a38c0f5f-bd58-4ed8-9f84-b3a11ef8400c#media-blob-url=true&id=9d3bb034-ef10-45b7-8690-b200c07ef6ad&collection=contentId-868384769&contextId=868384769&mimeType=image%2Fpng&name=image-20210104-213531.png&size=11781&width=384&height=47&alt=)

4.  This turns into either push or pull button when you have changes that can be pushed or pulled. Publish branch shows up when this is the first time you've made the branch and does the same thing as pushing.

    ![](blob:https://pong.atlassian.net/c9c57a12-03db-4354-a464-9f572ceafeb2#media-blob-url=true&id=805332e3-eadf-48f2-9db3-17d83091db9f&collection=contentId-868384769&contextId=868384769&mimeType=image%2Fpng&name=image-20210104-213550.png&size=50170&width=516&height=246&alt=)

5.  Before you push your version, you should Commit your changes, which creates a local save point in your version. Write a summary and description of what was worked when committing. Once you have committed, click *Push origin*.

    ![](blob:https://pong.atlassian.net/2a4ae45f-e545-4593-b9eb-afde0d56e699#media-blob-url=true&id=36919ea6-377b-49e0-baad-947d28de9e9e&collection=contentId-868384769&contextId=868384769&mimeType=image%2Fpng&name=image-20210104-222608.png&size=43898&width=394&height=309&alt=)

6\. If you've finished working and need your feature branch to be merged into the develop branch, then you NEED to make a **pull request**,which allows for you to discuss with your teammate of the changes you will be making. Click on the "create a pull request" will take you to the browser, where you can write down the details to what will be merged into the branch.

![](blob:https://pong.atlassian.net/7b2a0cd9-9192-4ab1-9cff-05dd0b992d27#media-blob-url=true&id=0f0e77f6-eac7-49ce-bec2-b7c0b09dc4a2&collection=contentId-868384769&contextId=868384769&mimeType=image%2Fpng&name=image-20210104-225753.png&size=26355&width=491&height=108&alt=)

7\. This will then take you to the open pull request (PR) page. Write down the details on what was worked on in this branch. PRs should have a reviewer that will look over your work before merging branches together. Add a reviewer on the right side before submitting the pull request.

![](blob:https://pong.atlassian.net/0202e9ba-675b-487d-8655-94b0b1b04cbb#media-blob-url=true&id=44de29ea-b691-4e7e-89ba-4663722c5a1d&collection=contentId-868384769&contextId=868384769&mimeType=image%2Fpng&name=image-20210104-213830.png&size=70129&width=1283&height=571&alt=)

Make sure to check you're requesting to merge into the correct branch. PoNG Center PRs into the **Develop branch**, and uses the Main branch for publication.

8\. The final step is other team members reviewing and approving your PR. If all conflicts are resolved then click *Merge pull request.* After that, the icon should turn purple and your branch has been merged!

![](blob:https://pong.atlassian.net/0913d35b-976f-4cab-9321-fbb8d850e46c#media-blob-url=true&id=3b8ab6ba-c7bc-4b8e-aa24-c87112beadfa&collection=contentId-868384769&contextId=868384769&mimeType=image%2Fpng&name=image-20200508-205509.png&size=29574&width=780&height=510&alt=)

Now that you have an understanding of version control, head over to [Our Git Flow](https://pong.atlassian.net/wiki/spaces/PS/pages/552501254) to learn about how PoNG Center implements this process in our game dev cycle!

* * * * *

Advanced Tools: Jira Smart Commands
-----------------------------------

These are special commands build into Jira that can be used to streamline your workflow when you are committing changes to your code on GitHub Desktop.

I will be going over three commands that do the following: comment on work tickets, move work tickets between swimlanes, and connect work tickets to git branches.

The commands must be placed in the subject or description area of a git commit and then push to the repo.

![](blob:https://pong.atlassian.net/29600a2c-90c9-4043-9d98-04f3e2c195b6#media-blob-url=true&id=7bffd20b-22f3-4457-b820-4ea588458b33&collection=contentId-868384769&contextId=868384769&mimeType=image%2Fpng&name=image-20210409-045939.png&size=12055&width=716&height=214&alt=)

~The first two examples will work but the last one won't because the work ticket tag is in the subject and the actual command is in the description. The whole command needs to be placed in one section.~

Commands also work on the command line and SourceTree

#### Comments:

`1[Ticket Tag] #comment [comment text] 2 3AP-100 #comment add a comment // Will write a comment on the AP-100 work ticket`

Using this command will write a comment in the comment section below a work ticket.

#### Transitions:

`1[Ticket Tag] #[Location] 2 3AP-100 #IN-PROGRESS // Moves ticket to the in progress swimlane`

This command moves tickets to different swimlanes. A very useful command that will save you quite a few visits to the Jira board.

Note that swimlane locations must be in all caps and any spaces replaced with dashes.

Here is what all locations we use will look like: #TO-DO, #IN-PROGRESS, #QA, #DONE

#### Connecting branches to tickets:

If you create a branch with the same name as a Ticket Tag it will link that branch to the ticket.

![](blob:https://pong.atlassian.net/2de639c8-0160-481c-9380-e134be871aed#media-blob-url=true&id=3c69a07d-f120-41b5-8572-906d7834ead8&collection=contentId-868384769&contextId=868384769&mimeType=image%2Fpng&name=image-20210409-052531.png&size=37749&width=1015&height=391&alt=)

![](blob:https://pong.atlassian.net/4698e158-e7b3-4912-8d84-4bd4e1e8aa73#media-blob-url=true&id=7ca01197-4e29-421c-83b3-ce2b7fc427fd&collection=contentId-868384769&contextId=868384769&mimeType=image%2Fpng&name=image-20210409-060351.png&size=5694&width=923&height=102&alt=)

If you click on the branch it will take you to this window where you can create a pull request for the branch.

![](blob:https://pong.atlassian.net/ac74c2d0-5647-4735-b623-65550677b258#media-blob-url=true&id=12359753-bc2e-4f04-bb8c-955906f86b09&collection=contentId-868384769&contextId=868384769&mimeType=image%2Fpng&name=image-20210409-055329.png&size=3302&width=395&height=113&alt=)

![](blob:https://pong.atlassian.net/1f968b9f-303c-457a-b961-ad05b0599618#media-blob-url=true&id=b8a7a99e-6333-445a-8a7f-d3513553f7e8&collection=contentId-868384769&contextId=868384769&mimeType=image%2Fpng&name=image-20210409-055555.png&size=10510&width=943&height=175&alt=)

Once the Pull Request is made it will also be displayed on the work ticket with the status of the PR. This is more a general function than a command but it is still useful and can speed the pull request process.

#### Combining Commands:

You can also combine commands on one line like so...

`1AP-100 #DONE #comment just finished // Will move AP-100 to done and 2 leave a comment saying "just finished"`

* * * * *

Additional Information:
-----------------------

[GitHub Desktop Documentation](https://docs.github.com/en/free-pro-team@latest/desktop "https://docs.github.com/en/free-pro-team@latest/desktop")--- Documentation for additional functions not covered by this guide. They also go through in-depth of actions written above, if you need more help.

[Resolving a merge conflict on GitHub](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/resolving-a-merge-conflict-on-github "https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/resolving-a-merge-conflict-on-github")--- Merging isn't always so smooth, and it's bound to have hiccups. Check out this documentation on basics of how to resolve merge conflicts on GitHub.

[*What is Git?*](https://www.youtube.com/watch?v=OqmSzXDrJBk "https://www.youtube.com/watch?v=OqmSzXDrJBk")---Classic questions. This is a great video that explains what version control is and its importance in software development.