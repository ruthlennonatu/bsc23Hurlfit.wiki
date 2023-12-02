# Week 5: Node JS (Calvin Harvey)

This week I looked into the Node JS framework.
Node.js is an open source runtime environment that allows a developer to run JavaScript code on a web browser.
Node contains multiple libraries that allow for the simplification of many JavaScript functions.
Node is commonly used to create webservers and APIs meaning its ideal for testing out pages and functions of our system.
It is for these reasons I've laid out that I recommend we use Node.js when creating our project.

## Links
https://nodejs.org/en/about

## Issue Handled
Developer: Connecting login page to database #21

# Week 5: Branch Naming Conventions - Gareth Craig.

I started implementing GitHub Actions that would require the devs to create branches that have specific naming conventions at the beginning of the branch name so that it makes reading who's branch a lot easier. The action still has some conditional flaws and relies on the user creating the pull request to be the same user who created the branch. This isn't ideal as it means peers cannot create a PR on behalf of another team member as it will flag as a fail. I will look further into the issue and then move on creating similar actions to force people to merge into a specific branch pattern.