# Getting Started

1. Get an account on the Docassemble Playground (instructions pinned in #clean-slate-app too)
   1. At the top right of the page (on https://interviews-dev.gbls.org) , there is a sign-in/signup button. Just click that and follow along to register.
   1. Click on your username in the top right - it’s a drop down - and click on 'Profile'.
   1. On that page, click the button for 'Other settings'. That's a drop down too.
   1. Select 'request developer account'
   4. Check if you now have a different menu. If not, go to the next step.
   5. Post in the Slack channel to let us know you’ve done that and we can let our partner know so they can approve it.
1. Set up your Github account in the Playground (for now, ask someone about how to do that)
1. DO NOT CREATE A FORK OF THE REPO for this purpose. Forks make it hard for reviewers to try out PRs.
1. Set up a new 'Project' (for now, ask someone about how to do that)
1. Request to be added as a collaborator on https://github.com/codeforboston/docassemble-juvenilesealing
1. In the Playground, in your Project, go to the 'Packages' folder and pull the master branch from https://github.com/codeforboston/docassemble-juvenilesealing
1. Make edits
1. Pick a name for a NEW BRANCH. Use the following naming convention: `number-short-description`. For example, if you're working on issue 42, simplifying the language in the form, you could name it `42-plain-language`. 
1. Create the NEW BRANCH on https://github.com/codeforboston/docassemble-juvenilesealing.
1. Make a PR from that branch to the master branch.

# Deleting Files (harder than you think)

If you don't follow a specific procedure, deleted files won't stay deleted.

The Docassemble Playground lets you push to and pull from Github. It's very basic, though, and interacts with Docassemble's Playground files in weird ways. When one person deletes a file, everyone on the team has to go through a process to make sure that file **stays deleted**.

## When someone else deletes a file

1. Someone merge their changes into the master branch.
1. Pull the latest code from the master branch.
1. In Playground, go to your Project.
1. Then go to Folders > Package Management > Files.
1. Using cmd+click or ctrl+click, un-highlight the to-be-deleted files in all the lists of files in the lower part of the page.
1. On that page, hit the 'Save' (button's at the bottom).
1. Go to edit each of the files to be deleted and click 'Delete' on each one.
1. Push all your changes (not sure if this one is needed, especially since it'd be pushing to a new branch).

## When you're deleting a file

1. Create a new branch.
1. You can use a cloned local version or you can do this in github.
1. Find all the files manually in the repo. If you can't find one, ask for help.
1. Delete it.
1. If you did this on your local machine, push your changes to that new branch.
1. Follow the instructions above.
