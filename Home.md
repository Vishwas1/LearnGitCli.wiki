Creating and working with Git Repo:::::::::::::::::::::::::::::::
	git init                                                           //initializing git
	git add --all                                                      // adding all the changes to the current branch
	git commit -m "Comment"                                            //commiting changes to the current branch
	git status                                                         //see status
	git branch                                                         //see branches
	git checkout -b "development"                                      //checkout developemnt branch
	git log                                                            //view history
        //go ahead and create a repo ... copy path
	git remote add origin https://github.com/Vishwas1/LearnGitCli      //Adding origin
	git push -u origin master                                          //pushing latest comit to the server 
	git pull origin master                                             //taking latest of master
	git diff --staged
	
