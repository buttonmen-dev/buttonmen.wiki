### To mirror the dev branch to the production branch

* Create a pull request on Github to 'production' from 'master' and accept it, OR
* git checkout upstream/production; git merge upstream/master; git push upstream/production

### To mirror some previous state of the dev branch to the production branch

* Create a pull request on Github to 'production' from the _CommitHash_ of the master branch that you want to mirror, and accept it, OR
* git checkout _CommitHash_; git push upstream/production (perhaps with the --force flag if necessary) 

### To change only the production branch

* Create a pull request to 'production' from a local repo.

### To adopt only a specific commit from the dev branch to the production branch

* git checkout upstream/production; git cherry-pick _CommitHash_; git push upstream/production