Within the FDA Repo is another repository - Framework. Framework provides base level functionality for validation and various WPF and MVVM related functions. To enable our developers to work on both projects simultaneously, framework was included as a submodule rather than a NuGet reference. There are some minor differences to your workflow that could be concerning if you are unfamiliar with git submodules, but with modern IDE's and Git GUI's, the pain is negligible. The following will walk through the process of cloning a fresh FDA (or just updating main for the first time with a submodule). Next, it will demonstrate the process of making a commit to the submodule within HEC-FDA. I'll demonstrate using the tools available in Visual Studio. I often prefer to work with GitHub Desktop as my source control tool, which has a slightly nicer interface, however, which is free, able to install without administrator privileges on government computers, and excellent. It also handles submodules well. 

Cloning a Fresh Repository
1. Open Visual Studio and from the splash screen, select **Clone a repository**.
![image](https://user-images.githubusercontent.com/64556723/221058811-d7d17a08-e547-4651-86da-4d5113991856.png)

2. Copy the git URL available on the home page of the FDA project and paste into the Repository Location, along with the path on your PC you'd like to save the repo. 
![image](https://user-images.githubusercontent.com/64556723/221058973-930705f5-a9ad-4fc2-bb76-89eac0939b1b.png)

Initializing your submodule 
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

Making Edits to the Submodule
1. Now you want to make an edit to Framework to test in FDA. Go for it! locally, it's treated as no different than any other project in your solution. Build, Run, debug as usual. To get edits to framework commited to git and pushed to the remote though, there are some minor differences that might cause you some alarm the first time.

2. For demonstration, I'll add a comment somewhere unimportant in framework.
![image](https://user-images.githubusercontent.com/64556723/221061576-c1054626-3c76-4340-9f31-42ceaeb7ae64.png)

3. Next I'm going to commit that change from visual studio. Notice visual studio respects your submodule by acknowledging multiple repositories. 
![image](https://user-images.githubusercontent.com/64556723/221061805-8a88971f-c349-4cc4-94c2-1a89b934ad11.png)

4. Push your commit. Notice the pop up window. Something is wrong. Your Framework repository is in a detached state. 
![image](https://user-images.githubusercontent.com/64556723/221062365-d9efd038-afb0-451a-9f42-504f937dc861.png)



