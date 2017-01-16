Since September 2014, we have been following a calendar for deployment in which we push new code to the prod site (www.buttonweavers.com) monthly.  Starting in November 2016, we will be doing pre-prod testing over the course of each month using two sites: the dev site (dev.buttonweavers.com), where any code can be installed provided it passes automated testing, and the staging site (staging.buttonweavers.com), where code destined for the next month's prod release is tested.

The rest of this page describes the deployment and merge schedule.

# What's happening now?

* As of 2016-11-06, we are in a period of open development for the December release

# Overall schedule

On day 2 of each month, we push new code to prod.  To support that schedule, around the middle of each month, we make a decision about which changes which have been tested on the dev site are ready to go to prod.  Those changes are all loaded on the staging site, and in the latter half of each month, we look for regressions on staging and prepare for the release.

At any time during the month, new code can be tested on the dev site --- the dev branch of the codebase is independent of the master -> staging -> prod pipeline.  The dev site is not guaranteed to be stable or functional, and, while we try to keep it running and maintain continuity in its database, in the worst case, we may need to wipe and rebuild the dev site database and we will not make heroic efforts to avoid this.

## The monthly schedule, by day

* days 02 - 03: initial push/test to prod:
    * on day 02, push code to prod
    * merge pulls with bugfixes for code currently on prod
    * push bugfixes merges to staging aggressively, for testing, and make sure bugfixes also get pushed to dev for consistency.
* day 04: make a call about how the push went:
    * based on outstanding bug reports from prod, choose one of:
        1. The push went badly: schedule a second push to prod, sometime between the next day and a week out.  Continue to aggressively test fixes on staging and dev.
        2. The push went well: end the merge freeze and move to a development footing
* days 04-N (depending on decision above) - 15: new development
    * barring emergencies, we won't push to prod again until the next month
    * merge proposed changes into the dev branch and try to update the dev site at least every few days 
* days 16 - 19: decide on changes for next month's release:
    * compile a list of all branches which have been merged into dev but not into master, and open a ticket proposing merging these into master
    * for each issue to be merged, require:
        * at least one person to weigh in that they have tested the proposed change and it is good
        * no dissenters weighing in that the proposed change should not be made
        * in case of disagreements, discuss and reach a rough consensus
* days 20 - 01: prepare for push to prod by testing on staging:
    * on day 20, merge all agreed-upon pulls to master, and load them onto the staging site
    * after day 20, do not merge any pulls to master which have new functionality not yet on staging
    * merge and load pulls which fix/complete functionality currently on staging 
    * push fixes to staging aggressively, for testing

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
* 2016-12 release: [#2132](https://github.com/buttonmen-dev/buttonmen/issues/2132)
    * 2016-11-06: start of dev period
    * 2017-01-15: code pushed to prod