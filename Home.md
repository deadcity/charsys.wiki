# Dead City Productions Character System Wiki

## Project Setup

If you'd like to contribute to the DCP Character System, we'd love to have you! Here's some stuff you should set up first before you get going:

1. Clone the repository.
2. Install (RVM)[http://rvm.io]. If you `cd` into the project repository, it'll tell you what version to install.
3. Install postgresql using your favorite package manager—probably apt-get or brew. Some of the gems in the bundle need it. (You may also want to have a utility for viewing your postgres database, but it's not required.)
4. `gem install bundler` and then `bundle install`.
5. Install the (Heroku Toolbelt)[https://toolbelt.heroku.com/].
6. Run `rake db:reset`.
7. Run `foreman start`. The server should run at localhost:5000.

## Getting Connected

We have a (Slack)[http://deadcity.slack.com/] chatroom set up for the project. Get one of the maintainers to invite you to it, register, and join the #charsys room. This is where project chatter and announcements happen.

## Development Workflow

If you're looking to do some work, claim an issue from the issues list for yourself and create a branch for it. (Do not work directly on master!!) When you're done with the issue, push the branch and submit a pull request that mentions the issues you worked on.

Someone will come along and review your pull request, and generally comment with either one of github's weird emoji or with revision suggestions. If you get the OK, you are clear to merge your branch provided that you resolve any merge conflicts that may have cropped up in the meantime.

When you merge to master, the system will automatically deploy your patch to the Heroku application. When deployment is finished, a notice will be autoposted in the #charsys chatroom.

## AAAA I messed something up!!

Not to worry! If you patch something and then suddenly the application is messed up, let @cmho know and I can roll Heroku back to the previous version temporarily while you fix your errors.