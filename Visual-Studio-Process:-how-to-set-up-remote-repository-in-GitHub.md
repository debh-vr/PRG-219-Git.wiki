### Create a Visual Studio local repository
_To set up the local repository_
 
1. Open the solution in Visual Studio
1. File Menu > Add to Source Control

### Create GitHub repository
_To create a new empty repository with no master branch_

1. Log into your GitHub account
1. In "Repositories" tab: Click New
1. Fill in repository name. DO NOT check "Initialize this repository with a README"
1. Click Create Repository

### Connect Visual Studio to remote repo

1. Open the new repo
1. Copy the URL (will be on upper right OR if not there, click "Clone..." button and copy from there)
1. In Visual Studio Team Explorer window...
1. Select Home > Sync > click Publish Git Repo
1. Paste copied URL (step 2) in yellow box
1. Click Publish (_to upload all source files to GitHub_)

Your solution is now in GitHub.
Remember, when using a remote repo with Visual Studio, you must first commit changes to the local repo, then Sync to push changes to the remote repo.



