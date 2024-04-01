## Brief Review of Accomplishments
* Major UI/UX Improvements
* Last form implemented: Travel Authorization
* Continuous deployment
* Increased cucumber tests and pytest tests

## What Went Well
* We were having issues with our burn down charts and not getting good information from them so we added weekends to the charts (even though most weekends did not contain much work) and we started assigning points to bugs we logged

* Much better logging and assigning of bug issues

## What Went Wrong
* Slow start coming back from spring break

* Waiting to push smaller PRs in

## Things that could be improved
* A better way to show evidence of cucumber testing. Curt suggested that we make sure we have every possible user path tested.

* Changing the settings on PyTest and coverage to ensure we are testing everything and filling all holes in coverage

## Burn Down Chart

<img width="544" alt="Screenshot 2024-03-31 at 9 31 04 PM" src="https://github.com/uiowaSEP2024/003_MAGNA/assets/69732849/299b41e8-d643-4dd5-aa4e-66eb950f3bbf">

## Metrics
_**Points Planned: 48**_

_**Points Completed: 36**_

_**Points Added: 5**_

_**Points Leftover: 17**_

_**PyTest Coverage: 86%**_

_**Cucumber Tests: 2284/2423 steps passed**_


## MVP Summary
* Currently the MVP is hosted on Heroku with a setup and seeded database. There are multiple working forms and admin specific features. User authentication is fully implemented.

## Problems encountered and their solutions
* Issue with continuous deployment to Heroku due to the pyproject.toml and poetry.lock not specifying a python version (i.e. "^3.7.11") when Heroku demanded a specific version of python (i.e. "3.8.1") for the push to not fail. The work around was to create a script that once pushed to main (and the continuous integration runs and passes) it will create a new temporary branch, change the python version, run the poetry lock, deploy to Heroku, and then delete itself.

* Small issue with a missing table on the Heroku deployment (django_sessions) which was do to incorrect migrations on the Heroku environment. The solution was to delete the temporary data on the deployment and rerun the migrations.

* We as a group did not have access to work over spring break and had a very slow start the first week back. Our solution was to sit down at the start of the next week and work together and get back on track.   

## Sprint 5 Goals
* Ensure every path of the UX is fleshed out and fully tested
* Implement email notifications to send to user and manager on form completion
* Plan to work around 3/4 of us having a midterm
* Explain to the client the reason some of their desired features won't be attainable in these last two sprints
