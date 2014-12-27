As of September 2014, we are following a calendar for deployment in which we plan to push new code to the prod site (www.buttonweavers.com) monthly, and to push code to the dev site (dev.buttonweavers.com) and approve code merges to the master branch, as needed to support the monthly prod code push. 

The rest of this page describes the deployment and merge schedule.

# What's happening now?

* As of 2014-12-24, merges of new code are frozen, and we are testing in preparation for the January prod push
* On 2015-01-02, code will next be pushed to prod

# Overall schedule

On day 2 of each month, we push new code to prod.  The remainder of the month is divided into three sections: (1) fixing bugs in what got pushed to prod; (2) approving new code and getting it onto dev; (3) preparing for the next push to prod.

We have limited time and only two sites, so the code is single-tracked except in case of emergencies --- the master, dev, and prod branches of the code (the last two correspond to the dev and prod sites) sit in a line: what gets accepted to master gets pushed to dev, and what's in dev gets pushed to prod within a month.  So our model requires small changes that can be tested on dev for less than a month before going to prod.

The primary purpose of the dev site is to support that schedule.  During phase 1 of the month, dev is kept in sync with prod except for critical bugfixes which will be pushed to prod immediately once they're tested.  Phase 2 of the month is the only time new code can be tested on dev, so we try to test as much new code as possible.  During phase 3, the dev branch has to become stable enough to become the prod branch, so new functionality is blocked and only bugfixes are allowed.

## The monthly schedule, by day

* days 02 - 03: initial push/test to prod:
    * on day 02, push code to prod
    * freeze on merging pulls for new functionality not yet on prod
    * merge pulls with bugfixes for code currently on prod
    * push bugfixes merges to dev aggressively, for testing
* day 04: make a call about how the push went:
    * based on outstanding bug reports from prod, choose one of:
        1. The push went badly: schedule a second push to prod, sometime between the next day and a week out.  keep the merge freeze in place.
        2. The push went well: end the merge freeze and move to a development footing
* WHILE we're still responding to a bad prod push:
    * continue freeze on merging pulls for new functionality not yet on prod
    * continue to merge pulls with bugfixes for code currently on prod  
    * continue to push bugfixes merges to dev aggressively, for testing 
    * on the scheduled date for the prod fix:
        * push code to prod
        * schedule a date to make another call about whether things are now stable
* days 04-N (depending on decision above) - 22: new development      
    * barring emergencies, we won't push to prod again until the next month
    * freeze is lifted; anything can be merged
    * on each of days 7, 11, 15, 19:
        * if master is known to be seriously broken (dev-blocker tickets exist), remind people to drop everything and fix those so we can push to dev
        * otherwise, push any new code to dev
    * other than the scheduled pushes, focus on merging code, not on pushing to dev
* days 23 - 01 (of next month): prepare for push to prod next month:
    * on day 23:
        * if master is known to be seriously broken (dev-blocker tickets exist), remind people to drop everything and fix those so we can push to dev
        * otherwise, push any new code to dev
    * freeze on merging pulls for new functionality not yet on dev
    * merge pulls which fix/complete functionality currently on dev
    * push fixes to dev aggressively, for testing

## The monthly schedule of when code is pushed to sites

* prod site (www.buttonweavers.com):
    * day 02: push major new code
    * day 05-N (if needed): push bugfixes
* dev site (dev.buttonweavers.com):
    * days 02 - N (if needed): push prod bugfixes, test heavily
    * day 07: push new functionality, test it
    * day 11: push new functionality, test it
    * day 15: push new functionality, test it
    * day 19: push new functionality, test it
    * day 23: push last new functionality, keep testing it
    * days 24-01: push bugfixes, test heavily

## The monthly schedule of when new functionality can be merged

* days 02 - 04-N (depending): only merge bugfixes for code on prod
* days 05-N (depending) - 22: all merges allowed
* days 23 - 01: only merge bugfixes/completions for code already on dev

# Log of activity under this schedule

* 2014-09-02: code pushed to prod
* 2014-09-04: moved to dev footing --- all merges allowed
* 2014-09-15: code pushed to dev
* 2014-09-19: no new code in master since last push
* 2014-09-27: code pushed to dev --- moved to merge-freeze footing
* 2014-10-02: code pushed to prod
* 2014-10-04: moved to dev footing --- all merges allowed
* 2014-10-15: code pushed to dev
* 2014-10-23: code pushed to dev --- moved to merge-freeze footing
* 2014-10-25: code pushed to dev
* 2014-10-28: code pushed to dev
* 2014-10-29: code pushed to dev
* 2014-11-02: code pushed to prod
* 2014-11-04: moved to dev footing --- all merges allowed
* 2014-11-15: code pushed to dev
* 2014-11-19: code pushed to dev
* 2014-11-23: code pushed to dev --- moved to merge-freeze footing
* 2014-11-27: code pushed to dev
* 2014-12-01: code pushed to dev --- prod push delayed to 2014-12-03
* 2014-12-04: code pushed to dev --- prod push delayed to 2014-12-06
* 2014-12-06: moved to dev footing --- prod push cancelled
* 2014-12-07: code pushed to dev
* 2014-12-24: code pushed to dev --- moved to merge-freeze footing
* 2014-12-27: code pushed to dev