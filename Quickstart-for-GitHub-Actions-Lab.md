# Quickstart for GitHub Actions Lab

_Create a wiki entry that explains the overall process and what the parts of the yaml file do_

## Overall Process
1. The first step is to create a .github/workflows directory if one does not already exist. This is done navigating to the main page of the repo on GitHub and clicking add file, then create new file with the name **.github/workflows/github-actions-demo.yml**. This creates the directories and the yaml file in a single step.
2. The QuickStart provided a yaml file and the contents of it were copied over to the github-actions-demo.yml file created in the first step.
3. Click Commit changes to the default branch (main) or create a new branch and start  a PR.
4. Commiting that file triggers the workflow because the push event runs the workflow.
5. Under the Actions tab, you can find your GitHub Actions Demo and within that click the name of the run we just kicked off - USERNAME is testing out GitHub Actions.
6. Within that job you can click Explore GitHub Actions and see a log that shoes each step and how they were processed.

## yaml file

name: the name of the file

run-name: the name of this job

on: what triggers the workflow, in this case after a push is made to the repo

runs-on: the runner of the file, in this case ubuntu-latest version

steps: all the steps of the workflow, including the actions that take place in each step

echo prints out a message to the console

