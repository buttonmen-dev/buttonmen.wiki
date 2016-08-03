Since September 2014, we have been following a calendar for deployment in which we plan to push new code to the prod site (www.buttonweavers.com) monthly, and to push code to the dev site (dev.buttonweavers.com) and approve code merges to the master branch, as needed to support the monthly prod code push. 

The rest of this page describes the deployment and merge schedule.

# What's happening now?

* As of 2016-08-02, we are in a merge freeze to validate the August release
* On 2016-08-04, we will decide whether to enter open development for the September release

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
* days 04-N (depending on decision above) - 26/27: new development      
    * barring emergencies, we won't push to prod again until the next month
    * freeze is lifted; anything can be merged
    * on each of days 7, 11, 15, 19:
        * if master is known to be seriously broken (dev-blocker tickets exist), remind people to drop everything and fix those so we can push to dev
        * otherwise, push any new code to dev
    * other than the scheduled pushes, focus on merging code, not on pushing to dev
* days 27 - 01 (of next month): prepare for push to prod next month:
    * 5 days before the next prod release (usually the 27th or 28th):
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

Various tickets contain a full log of pushes to sites --- [dev](https://github.com/buttonmen-dev/buttonmen/issues/217), [prod](https://github.com/buttonmen-dev/buttonmen/issues/700), [jenkins](https://github.com/buttonmen-dev/buttonmen/issues/1377) --- this is a log of pushes to prod and changes to the merge policy for new code, and does not contain code pushes to dev or jenkins:

* 2014-09 release:
    * 2014-09-02: code pushed to prod
    * 2014-09-04: start of next dev period
* 2014-10 release:
    * 2014-09-27: merge freeze
    * 2014-10-02: code pushed to prod
    * 2014-10-04: start of next dev period
* 2014-11 release:
    * 2014-10-23: merge freeze
    * 2014-11-02: code pushed to prod
    * 2014-11-04: start of next dev period
* 2014-12 release (cancelled):
    * 2014-11-23: merge freeze
    * 2014-12-01: prod push delayed to 2014-12-03
    * 2014-12-04: prod push delayed to 2014-12-06
    * 2014-12-06: prod push cancelled; start of next dev period
* 2015-01 release:
    * 2014-12-24: merge freeze
    * 2015-01-02: code pushed to prod
    * 2015-01-04: start of next dev period
* 2015-02 release:
    * 2015-01-24: merge freeze
    * 2015-02-02: code pushed to prod
    * 2015-02-04: start of next dev period
* 2015-03 release:
    * 2015-02-23: merge freeze
    * 2015-03-02: code pushed to prod
    * 2015-03-18: start of next dev period (no reason for delay)
* 2015-04 release:
    * 2015-03-30: merge freeze
    * 2015-04-06: code pushed to prod
    * 2015-04-08: start of next dev period
* 2015-05 release:
    * 2015-04-28: merge freeze
    * 2015-05-02: code pushed to prod
    * 2015-05-04: start of next dev period
* 2015-06 release:
    * 2015-05-24: merge freeze (effectively)
    * 2015-06-04: code pushed to prod
    * 2015-06-06: start of next dev period
* 2015-07 release:
    * 2015-06-28: merge freeze
    * 2015-07-02: code pushed to prod
    * 2015-07-04: start of next dev period
* 2015-08 release:
    * 2015-07-23: merge freeze
    * 2015-08-02: code pushed to prod
    * 2015-08-04: start of next dev period
* 2015-09 release:
    * 2015-08-28: merge freeze
    * 2015-09-02: code pushed to prod
    * 2015-09-04: start of next dev period
* 2015-10 release:
    * 2015-09-25: merge freeze
    * 2015-10-02: code pushed to prod
    * 2015-10-04: start of next dev period
* 2015-11 release:
    * 2015-11-03: merge freeze
    * 2015-11-06: code pushed to prod
    * 2015-11-09: start of next dev period
* 2015-12 release (cancelled):
    * 2015-11-30: merge freeze
    * 2014-12-01: prod push cancelled; start of next dev period
* 2016-01 release:
    * 2015-12-31: merge freeze
    * 2016-01-03: attempted prod push (reverted)
    * 2016-01-05: code pushed to prod
    * 2016-01-10: start of next dev period
* 2016-02 release: [#1915](https://github.com/buttonmen-dev/buttonmen/issues/1915)
    * 2016-01-28: merge freeze
    * 2016-02-02: code pushed to prod
    * 2016-02-04: start of next dev period
* 2016-03 release: [#1941](https://github.com/buttonmen-dev/buttonmen/issues/1941)
    * 2016-02-28: merge freeze
    * 2016-03-04: code pushed to prod
    * 2016-03-06: start of next dev period
* 2016-04 release: [#1965](https://github.com/buttonmen-dev/buttonmen/issues/1965)
    * 2016-03-28: merge freeze
    * 2016-04-06: code pushed to prod
    * 2016-04-09: start of next dev period
* 2016-05 release: [#1980](https://github.com/buttonmen-dev/buttonmen/issues/1980)
    * 2016-04-28: merge freeze
    * 2016-05-02: code pushed to prod
    * 2016-05-04: start of next dev period
* 2016-06 release: [#1986](https://github.com/buttonmen-dev/buttonmen/issues/1986)
    * 2016-05-28: merge freeze
    * 2016-06-02: code pushed to prod
    * 2016-06-06: start of next dev period
* 2016-07 release: [#2056](https://github.com/buttonmen-dev/buttonmen/issues/2056)
    * 2016-07-02: merge freeze
    * 2016-07-04: code pushed to prod
    * 2016-07-06: start of next dev period
* 2016-08 release: [#2062](https://github.com/buttonmen-dev/buttonmen/issues/2062)
    * 2016-07-28: merge freeze
    * 2016-08-02: code pushed to prod
