### To mirror the dev branch to the production branch

* Create a pull request on Github to 'production' from 'master' and accept it, OR
* git checkout upstream/production; git merge upstream/master; git push upstream/production

### To change only the production branch

* Create a pull request to 'production' from a local repo.

### To adopt only a specific commit from the dev branch to the production branch

* git checkout upstream/production; git cherry-pick <SHA_of_commit>; git push upstream/production