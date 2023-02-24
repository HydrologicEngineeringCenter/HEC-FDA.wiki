# Background
The team has decided to merge in the HEC MVVM Framework repository https://github.com/HydrologicEngineeringCenter/Framework into the HEC-FDA repository to be developed and maintained directly within the HEC-FDA solution. The old repository will cease to be maintained, and the most up to date packages and source should be pulled directly from HEC-FDA. This document describes the process used to perform that merging, while maintaining the commit history from Framework. 

# Tools
This work will be performed using a combination of command prompt and GitHub desktop. 

# Clone the repositories
I pulled an up to date clone of HEC-FDA and Framework to my machine. In my case, they both already existed, I just needed to run a git pull operation, which I did through GitHub Desktop. 
![image](https://user-images.githubusercontent.com/64556723/221249547-666a8372-8bf8-4bc8-a61a-fac968f814bd.png)

# Work on a Branch
# Work on a branch
Pull requests are cool, so don't commit this straight to main. Start by creating a new branch of HEC-FDA locally. Call it something like CICD/MergeRepositories. In GitHub Desktop: 
![image](https://user-images.githubusercontent.com/64556723/221270548-bf8ee4c2-92a0-4143-8b62-7be2aefaa284.png)

# Add the Incoming Repository as a Remote
1. Here we're going to switch into command line world. Open HEC-FDA in Visual Studio. Go to Tools|Command Line|Developer Command Prompt. 
![image](https://user-images.githubusercontent.com/64556723/221251643-620a1bca-c877-4029-bbd5-9bb363e62527.png)

2. We're going to add the incoming repository (Framework) as a remote to the base (HEC-FDA). Later we'll pull from remote to bring in all Framework's files. First though, add Framework as a remote. "git remote add {Name of the Repo} {Path to the .git folder of the incoming Repo}". In my case, this command will look like the following:
![image](https://user-images.githubusercontent.com/64556723/221252213-5b0ac749-5d98-459e-97de-5045ebe3b6a5.png)

# Pull info from Remote
Now that we're added as a remote, lets pull in the information from it. Stay in your command prompt. Use command "git fetch {Name of the Repo}" to pull down the branch info. 
![image](https://user-images.githubusercontent.com/64556723/221252920-e75d4595-2a75-4c3f-accd-81428cf413de.png)

# Merge
Now we're going to merge everything. in the same prompt, use "git merge {Branch Identifier) --allow-unrelated-histories". The Branch Identifier is the branch of the incoming you want to bring in. The list of available are visible in your command prompt from the output of your fetch. They're something like {RepoName} + "/" + BranchName}. 
![image](https://user-images.githubusercontent.com/64556723/221272135-e835562a-de8e-4b54-984e-24ad5ffc645d.png)

# Fix Merge Issues
There's going to be issues with the merge undoubtably. Fix these as you would any other merge conflict. Once your finished, make the commit and push to main. You did it! You can check that the history is still there quickly by opening a .cs from the imported repository and checking the git history on it. You should still see the history from the other Repo. 
