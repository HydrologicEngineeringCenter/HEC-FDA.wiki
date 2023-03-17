# Introduction
This document is to show how to remove accidentally committed files from git version control. There's a few different cases where this happens, and different solutions for different mistakes. Here I'll address committing a text or binary file both locally and remote. 

# Text Files
Text files are easier to deal with because they're unlikely to cause us any issues with storage or download speeds because they're so small. Accidentally committing text is no big deal. We'll handle this super easy. 

# Binary Files
Binaries can be big. Potentially really big. These increase the size of our overall repo which slows down cloning and uses up our limited space in GitHub (5Gb). Big repos take a long time to clone, which is the first step when we run checks on GitHub's servers. So big repos slow us down every check we run. We want to be small as reasonably possible. Also important to note, once a file has been committed, even if you delete it and commit that change, it still exists in the history, and so is still technically part of the repo, taking up space. This is why we'll handle bad binary commits differently.  