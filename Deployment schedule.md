As of September 2014, we are following a calendar for deployment in which we plan to push new code to the prod site (www.buttonweavers.com) monthly, and to push code to the dev site (dev.buttonweavers.com) and approve code merges to the master branch, as needed to support the monthly prod code push. 

The rest of this page describes the deployment and merge schedule.

# What's happening now?

* As of 2014-11-02, we are in a pull freeze while the November push to prod is tested --- only bugfixes for prod bugs can be merged
* New code will be pushed to prod as bugfixes become available
* On 2014-11-04, we will decide whether to lift the freeze

# Overall schedule

The overall idea in words: on day 02 of each month, we push new code to prod.  After that, we focus on fixing any bugs in what got pushed to prod, and keep that focus for a couple of days to a week or more, depending on how well/badly the push went.  Once we're satisfied that prod is reasonable, we spend a couple of weeks focused on merging new code, and get that new code onto dev so testers can test it.  For the last week or so of the month, we stop adding new functionality and get what's already on dev ready to go to prod.  Then the cycle repeats.

## The monthly schedule, by day

* days 02 - 03: initial push/test to prod:
  * on day 02, push code to prod
  * freeze on merging pulls for new functionality not yet on prod
  * merge pulls with bugfixes for code currently on prod
  * push bugfixes merges to dev aggressively, for testing
* day 04 (optionally up to day 10): make a call about how the push went:
  * based on outstanding bug reports from prod, schedule a second push to prod, sometime between the next day and a week out      
  * continue freeze on merging pulls for new functionality not yet on prod
  * continue to merge pulls with bugfixes for code currently on prod  
  * continue to push bugfixes merges to dev aggressively, for testing 
* days 04-11 (depending on decision above) - 14: new development      
  * on day 05-11 (depending etc): push code to prod
  * barring emergencies, we won't push to prod again until the next month
  * freeze is lifted; anything can be merged
  * focus will be on merging new code, not on pushing to dev
* days 15 - 22: continue new development:
  * on day 15, push new code to dev unless master is known to be seriously broken (dev-blocker tickets exist), in which case drop everything and fix those problems so we can push to dev
  * freeze is still off; anything can be merged
  * on day 19, push new code to dev again unless master is known to be seriously broken (dev-blocker tickets exist), in which case drop everything and fix those problems so we can push to dev
  * other than those two pushes, focus on merging code, not on pushing to dev
* days 23 - 01 (of next month): prepare for push to prod next month:
  * on day 23, push new code to dev again unless master is known to be seriously broken (dev-blocker tickets exist), in which case drop everything and fix those problems so we can push to dev
  * freeze on merging pulls for new functionality not yet on dev
  * merge pulls which fix/complete functionality currently on dev
  * push fixes to dev aggressively, for testing

## The monthly schedule of when code is pushed to sites

* prod site (www.buttonweavers.com):
  * day 02: push major new code
  * day 05-11 (depending): push bugfixes
* dev site (dev.buttonweavers.com):
  * days 02 - 04-11 (depending): push bugfixes, test heavily
  * day 15: push new functionality, start testing it
  * day 19: push more new functionality, keep testing it
  * day 23: push last new functionality, keep testing it
  * days 24-01: push bugfixes, test heavily

## The monthly schedule of when new functionality can be merged

* days 02 - 05-11 (depending): only merge bugfixes for code on prod
* days 05-11 (depending) - 22: all merges allowed
* days 23 - 01: only merge bugfixes/completions for code on dev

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
