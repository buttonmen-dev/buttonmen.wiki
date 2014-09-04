_N.B. As of September 2014, the schedule part of this is deprecated in favor of [[Deployment schedule]].  The git hints on this page are probably still germane._

## Introduction

In github, we use the "master" branch of buttonmen-dev/buttonmen for the code which is deployed on dev.buttonweavers.com.  We use the "production" branch for the code which is deployed on www.buttonweavers.com.

In non-emergency situations:
* Pull requests may be approved on the dev site when they pass regression testing at jenkins.buttonweavers.com
* Pull requests may be approved on the main site after the code has been run on the dev site for 24 hours

### Implementation: pull request freeze on dev every Thursday (U.S. time)

Each week, we have a one-day freeze in which non-emergency pull requests to "master" should not be approved, so that we can test the code at the head of the "master" branch for 24 hours on dev before pushing it to production.

This freeze takes place on Thursdays (as measured in U.S. time, i.e. UTC-4 or so) - the timing is not strict.  In general, it's fine to continue development and submit pull requests any time, but don't *approve* any pull requests on Thursday.

### Implementation: pull from master to production every Friday (U.S. time)

New code will be deployed on www.buttonweavers.com by issuing and approving a pull request from master to production on Friday mornings at around 07:00 U.S. Eastern time (still UTC-4 or so), then doing a site update.

After the pull request is approved, the pull freeze is over, and new pulls can be approved on master again.

### Emergency change timing

Use your judgment.

### Links

See [[Deploying commits to the production branch on Github]] for syntax of various pull requests from master to production.
