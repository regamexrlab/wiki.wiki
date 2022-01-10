**Summary:** This doc breaks down the [Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow "https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow") that our ReGame-XR developers utilize.

This doc was written with the assumption that you are familiar with Git/Github and Jira. If you are not familiar with any of these tools, please refer to these links before continuing:

[How to Use Jira](https://github.com/regamexrlab/wiki/wiki/Jira-101 "https://github.com/regamexrlab/wiki/wiki/Jira-101")

[Working w/ Git or Github](https://github.com/regamexrlab/wiki/wiki/Working-with-Git-or-GitHub "https://github.com/regamexrlab/wiki/wiki/Working-with-Git-or-GitHub")

* * * * *

Whenever we have a new project the first thing that should be done is create a git repository for our project. Then, create a **Develop** branch off the **Main** branch of the repo.

![Figure 1: Depiction of a general git work flow.](https://cdn.discordapp.com/attachments/850060517653086299/900876192062767104/gitflowchart_1.png)

The **Main** branch holds our base code and all of the versions of our project that are ready to be released to our client. Releases are made from main. When you make a release to send to the client, mark the commit on main with a **Tag**.

The **Develop** branch is where lots of features will be checked out and given their own branch. Once the feature is finished and thoroughly tested that branch will be brought back into develop. As features are completed and brought into Develop we want to merge Develop into Main routinely. This way our Main stays up to date. As depicted in the above picture.

The features you make off this branch should be named after what you are developing with the Jira work ticket ID.

The chart below depicts the flow of working on a Feature branch and how its brought into Develop:

![Git Flow](https://cdn.discordapp.com/attachments/850060517653086299/900876794377420870/Git_Flow.png)

> Make sure you are using Github when you create a pull requests, so the process is documented and transparent to everyone on the team.
> Also, when assigning someone to review a pull request into our Main branch be sure to have more than one person review it.

* * * * *

### Code Review Process

Here are a few keys concepts to keep in mind before you close a pull request.

1.  **Test everything mentioned in the exit criteria.**\
    If a the branch is approved and brought into our develop branch with bugs, then the blame can fall on the reviewer for not properly testing the branch before approving it.

2.  **Compare the feature branch with the work ticket or issue it is meant to fulfill.**\
    It is very common to start developing and lose sight of the scope of what you are working on. This is why we use tickets, to have a written trail of our decisions. Check the work ticket or issue that relates to this pull request and make sure they match up. Ask questions like: "Are both descriptions and exit criteria similar?", "How does this feature help our team?", etc. As a reviewer, you have an outside perspective on what is being reviewed, so its easier to see if a branch is out of scope for our project.

**PR reviewing is an iterative process!**

As much as we want to get things done right the first try, that is not usually the case. You should expect that your work will need some fine tuning, so our product has an equal amount of polish.

* * * * *

### Merge Conflicts

During the PR review process its possible for you to run into a **merge conflict**. This is an event that occurs when Git is unable to automatically resolve differences in code between two commits. 

![Merge Conflicts](https://cdn.discordapp.com/attachments/850060517653086299/900877842882121818/Merge_Conflict.png)<br>
<i><sub>This picture illustrates a simple example of a merge conflict. Since the same text has been altered, when develop is pulled into main is will cause conflicts.</sub></i>

**Step by Step Guide:**\
[Git has its own walk-through](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/resolving-a-merge-conflict-on-github "https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/resolving-a-merge-conflict-on-github") on how to handle merge conflicts. Please read through this to understand the process and **please** reach out to a lead developer if you have further questions.

[In-Depth Video Guide](https://www.youtube.com/watch?v=__cR7uPBOIk "https://www.youtube.com/watch?v=__cR7uPBOIk") (The website looks a little different but all the steps are the same)

**※ There is not an all-encompassing process to deal with merge conflicts.**

Sometimes they are typos, small misunderstandings, or developers deviate from the initial ideas. In the latter case, the developer, code reviewer, and any other parties involved should meet to resolve the conflict.   After, make sure everyone talks about why the conflict happened. The design documents that are made for every project are what everyone should be referring to when they are working.  If there is a misunderstanding then it needs to be clarified in the design doc, as well.

### How to be proactive against Merge Conflicts
<p>A good practice to avoid merge conflicts is comparing the branches you want to merge beforehand.  Fortunately, GitHub does this automatically when you start a pull request.</p>

![Compare Merge Request](https://cdn.discordapp.com/attachments/850060517653086299/900879525859184660/Compare_Merge_Request.png)

As you can see, the right side is being compared to the left side.  Scroll down and you will see the line-by-line differences between the code. This [link](https://github.com/octocat/linguist/compare/master...octocat:an-example-comparison-for-docs "https://github.com/octocat/linguist/compare/master...octocat:an-example-comparison-for-docs") will take you to a repo with examples of merge conflicts.

<i>※ You do not need to start the pull request to see the comparison </i>

Every story in the ticket needs a person to QA, which in GitHub terms would be a reviewer. 

The description in the PR should cover the steps and all the exit criteria that must be met for the reviewer to approve.  You must get approval from the reviewer before merging the branches! 

![Example of Pull Request](https://cdn.discordapp.com/attachments/850060517653086299/930148323623567410/PR.png)

* * * * *

### Issues

Okay---so what happens if things aren't working or the build needs some changes made to it?![:thinking:](https://pf-emoji-service--cdn.us-east-1.prod.public.atl-paas.net/standard/a51a7674-8d5d-4495-a2d2-a67c090f5c3b/32x32/1f914.png)

That's where Git Issues come into play!

An [issue](https://guides.github.com/features/issues/ "https://guides.github.com/features/issues/") is a way to keep track of tasks, enhancements, and bugs for our projects. They should be made when a reviewer or client requests a change to our project. Issues are easy to use but difficult to master. Please check the link above the gives an in depth guide on how to utilize issues.

For more information on Issues check out these links:

* [Creating Issues](https://docs.github.com/en/github/managing-your-work-on-github/creating-an-issue "https://docs.github.com/en/github/managing-your-work-on-github/creating-an-issue")
* <a href="https://www.youtube.com/watch?v=WMykv2ZMyEQ" target="_blank">GitHub Issues - Git and GitHub for Poets</a>