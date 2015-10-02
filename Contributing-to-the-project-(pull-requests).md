**Note:** _these examples assume you are using the master branch (default in our project)_

### Forking the aloja repo from github

`https://github.com/npoggi/aloja#fork-destination-box`
`git clone https://github.com/YOUR_USER/aloja.git && cd aloja`
`git remote add upstream https://github.com/Aloja/aloja.git`

### Syncing the repo
`git fetch upstream`
`git merge upstream/master`

### Commit your files, 

**Note:** as a norm, you should commit just one thing per commit, not group many different things in one.  So we can cherry pick commits and that messages really represent the change in the files

for the message use "COMPONENT: Summary"

`git commit -m "WEB: Adding a missing period at the end of the README.md file" README.md`

### Contributing your changes 
`git push origin master`

To issue a "pull request" you can either use the github web interface (https://help.github.com/articles/using-pull-requests):
`https://github.com/YOUR_USER/aloja/pulls`

Or directly with the hub command (More at: https://hub.github.com/)
`hub pull-request`
