# **STOP**
This path of dependency was abandoned for a simpler inclusion of the Framework source code directly in this repository. The old page will no longer be maintained, and the latest code for framework is available in this repo. This page is being maintained because it gives a good explanation of using Git Submodules with Visual Studio if at some point we do decide to include a piece of shared code as a submodule in the project. This is now an archive of an investigation of a dependency strategy we did not implement in the end. 

# Introduction
Within the FDA Repo is another repository - Framework. Framework provides base level functionality for validation and various WPF and MVVM related functions. To enable our developers to work on both projects simultaneously, framework was included as a submodule rather than a NuGet reference. There are some minor differences to your workflow that could be concerning if you are unfamiliar with git submodules, but with modern IDE's and Git GUI's, the pain is negligible. The following will walk through the process of cloning a fresh FDA (or just updating main for the first time with a submodule). Next, it will demonstrate the process of making a commit to the submodule within HEC-FDA. I'll demonstrate using the tools available in Visual Studio. I often prefer to work with GitHub Desktop as my source control tool, which has a slightly nicer interface, however, which is free, able to install without administrator privileges on government computers, and excellent. It also handles submodules well. 

# Cloning a Fresh Repository
1. Open Visual Studio and from the splash screen, select **Clone a repository**.
![image](https://user-images.githubusercontent.com/64556723/221058811-d7d17a08-e547-4651-86da-4d5113991856.png)

2. Copy the git URL available on the home page of the FDA project and paste into the Repository Location, along with the path on your PC you'd like to save the repo. 
![image](https://user-images.githubusercontent.com/64556723/221058973-930705f5-a9ad-4fc2-bb76-89eac0939b1b.png)

# Initializing your submodule 
1. Once you've successfully got the parent repo (HEC-FDA) on your machine, you'll notice that Visual Studio is failing to load some projects. It's because the files in the submodule weren't pulled in the clone, so Visual Studio can't find them. You'll see a bunch of Unable to find project errors NU1104 and some helpful images in your Solution explorer. 
![image](https://user-images.githubusercontent.com/64556723/221059614-0dbc04a4-e8bb-455a-850d-396968a9a607.png)

2.The submodule "version" is saved by the parent repository based on the last commit to that submodule. To pull the files from remote for your submodule, first, open a developer command prompt from Visual Studio. 
![image](https://user-images.githubusercontent.com/64556723/221060142-6e369eef-6b96-41e5-9d4b-239806889726.png)

3.In Command prompt, init your submodule. This alerts git that from now on, it needs to recognize that there's a submodule in here. The command is "git submodule init".
![image](https://user-images.githubusercontent.com/64556723/221060428-eb18c37b-3517-4dd5-909a-7ca44918f6d2.png)

4.Now that git knows you have a submodule, lets pull the files down for the first time. In that same command prompt, use "git submodule update".
![image](https://user-images.githubusercontent.com/64556723/221060660-5f206975-9767-45c9-ab11-e757a49214fe.png)

5.Congrats! The tricky part is done. No more command line. Restart Visual Studio and Open the HEC-FDA solution. You'll notice all your projects load appropriately this time. You can now build, develop, run FDA like you always do. 
![image](https://user-images.githubusercontent.com/64556723/221060903-fe00c19a-66ae-4d41-9e98-27ea054c03cb.png)

# Making Edits to the Submodule for the first time
1. Now you want to make an edit to Framework to test in FDA. Go for it! locally, it's treated as no different than any other project in your solution. Build, Run, debug as usual. To get edits to framework commited to git and pushed to the remote though, there are some minor differences that might cause you some alarm the first time.

2. For demonstration, I'll add a comment somewhere unimportant in framework.
![image](https://user-images.githubusercontent.com/64556723/221061576-c1054626-3c76-4340-9f31-42ceaeb7ae64.png)

3. Next I'm going to commit that change from visual studio. Notice visual studio respects your submodule by acknowledging multiple repositories. 
![image](https://user-images.githubusercontent.com/64556723/221061805-8a88971f-c349-4cc4-94c2-1a89b934ad11.png)

4. Push your commit. Notice the pop up window. Something is wrong. Your Framework repository is in a detached state. That means it's not connected to a branch at all. We want to set it to be a branch. If we set it to main, we'll be committing directly to main, which isn't cool. Let's set it to a new branch. 
![image](https://user-images.githubusercontent.com/64556723/221062365-d9efd038-afb0-451a-9f42-504f937dc861.png)

5. To set the new branch for framework, check out the UI for Git Changes. Combobox 1 contains each repository, and Combobox 2 contains the associated branch. Open combobox 2.
![image](https://user-images.githubusercontent.com/64556723/221065754-4d63bc21-be7d-4325-9c27-c9318e14b889.png)

6. Click the little arrow next to framework to expand the tree. Notice you have one option. Master. We don't want to do that. We'd rather make a pull request. That's our team SOP. Click New Branch at the top instead. 
![image](https://user-images.githubusercontent.com/64556723/221066012-707a12b8-d528-4618-891c-cbdcf18fc057.png)

7. Now create that new branch. Give it a useful name, select the appropriate repository "Framework" and let it be based on whatever branch you're working on right now, which is that detached head state, so you just have the weird hashed ID you see in the screenshot as a name. I'm already on branch for the FDA repo, but if I weren't I would create a new branch here like I do in the next section "Making new edits with a submodule".
![image](https://user-images.githubusercontent.com/64556723/221066257-600da973-30a0-4306-9694-75c1f47d73b0.png)

8. To confirm you've now got the right branch checked out, open the branch comboBox and take a look.
![image](https://user-images.githubusercontent.com/64556723/221066472-5c1a97b2-e401-4d4f-a03e-afa0a177b2e7.png)

9. Now when you go to push, you'll have see Framework is pushing where we'd like it to go. Push. I should see a new branch on the Framework Remote. And I do! 
![image](https://user-images.githubusercontent.com/64556723/221066733-48871fce-323b-4663-a4e1-5dbfe8a12d7c.png)
![image](https://user-images.githubusercontent.com/64556723/221067077-82b1dd86-1d61-4c5d-bf17-3cda7c43d7e2.png)

10. Notice you've still got a change in you Git Changes. This is the Submodule reference. It's no longer referencing the detached headless framework state, it's reference the branch you made and pushed to Remote. Commit this so your remote repository knows where it should look for that repo. 
![image](https://user-images.githubusercontent.com/64556723/221067281-e4c9032d-9a93-4521-bca1-a87888c32885.png)

11.Now lets assume you're ready to merge your changes into main HEC-FDA. Make a pull request as usual. By committing that last update, the remote server will know to check the branch when it goes to build and run tests. Make sure you also submit a pull request in Framework to bring your changes into master there.

12. You win! Well done. Changes made and you're all configured.  

# Making new edits to a submodule
1. That first time setup is confusing, but there's a lot of steps you can skip from now on. Lets say you want to make some changes to both Repos again. Lets create a new branch, and just name them both the same. That'll let us pretend this is all one repo. 
![image](https://user-images.githubusercontent.com/64556723/221069200-75de0f3f-f917-486d-a5d6-0942cc8a59c3.png)

2. Now you've got both Repos on a new branch. Do your development, make your commits like normal. Here I've made edits to both framework and FDA. 
![image](https://user-images.githubusercontent.com/64556723/221069544-8a153417-c1e3-467d-89aa-7b6cbc0ae579.png)

3. after I make those commits, we'll see a submodule update again for FDA. It's the tracker that lets remote know what branch to pull in later. Commit it too. 
![image](https://user-images.githubusercontent.com/64556723/221069726-5c456ee0-1093-4d19-8845-3315b49428f9.png)

4. Push. Notice you're pushing to both branches, 1 commit to Framework , 2 commits to FDA. The second commit to FDA is the token pointing at the right branch and commit of framework. 
![image](https://user-images.githubusercontent.com/64556723/221069891-730499d1-f419-46c8-99a1-f6032bdf5906.png)

