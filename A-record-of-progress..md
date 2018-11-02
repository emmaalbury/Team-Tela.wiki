Welcome to the Team-Tela wiki!

Monday (22/10/18)
- Created Trello account, added collaborators
- Forked the repo and cloned it, added collaborators
- Signed up to Heroku, and connected to via local repo's
- Shared steps on Trello
- Added team details to the google doc
- Started research on Heroku, Rails and Travis
- Connected Travis CI to Github
- Connected Travis CI to Heroku
- Started setup .travis.yml file in app (including encrypted Heroku key)
- Laura and Ayo unable to attend

Tuesday (23/10/18)
- Debrief Laura and Ayo
- Devise setup and running
- Debugged Travis CI (needed to add specific script to .travis.yml file)

Wednesday (24/10/18)
- Further debugging of Travis CI (issue with certification)
- Deinstalled and re-installed Heroku and Travis CI. Now functioning
- Sign in/Sign up/Log in functionality created
- Tom unable to attend

Thursday (25/10/18)
- Tests written (which tests?)
- Debugging of Travis not deploying after branches have merged (need to wait until build has completed before merging)
- Debugged commits not being visible on master after merging
- Issues with branches and merging resolved

Friday (26/10/18)
- Refactored tests to use methods from helper file.
- Added new lines to posts
- Discussed git flow
- Made plan of action for each pair

Monday (29/10/18)
- Sieved through AWS documentation and youtube
- Found that Elastic Beanstalk was the thing for us!
- Set up a working AWS site
- Set up linting (RuboCop)
- Set up test coverage (SimpleCov)
- Wrote ReadME.md

Tuesday (30/10/18)
- enabled deleting of posts (test, model, controller, view)
- TDD nav bar on page
- Included delete button
- Understood controller specs
- Import/export db from Heroku

Wednesday (31/10/18)
- Broke our AWS
- Gained access to the AWS db
- Rebuilt the AWS environment - fixing the AWS site
- Lost partial info in AWS db - not to be found again
- Lost access to our AWS db again
- Went through our modifications one by one, making sure if the AWS site broke again we knew exactly with what.
- Didn't break it again, only had to re-set the master password on DB instance and then add another security rule (rds-launch-wizard (sg-096873fc7545d3cc9))
- enabled editing of posts (test, model, controller, view)
- Setup CodeClimate

Thursday (1/11/18)
- Implemented "Socialization" gem. Backend functionality working. Successfully saving to database.

Friday (2/11/18)
- Created show method and views
- Attempted to get front-end functionality working with Socialization. 
Stuck getting the like count to link to the "like" button. In retrospect I would not have used "Socialization,
I would have created this functionality from scratch. 