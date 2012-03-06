You can easily make your team assignment app available for everyone on the web, using Heroku.

To do this, follow these steps:

Create a Heroku account for yourself at [heroku.com](http://heroku.com/), if you don't already have one

Next, in a shell terminal on your machine, type:
 
      heroku login

It will prompt for your Heroku credentials from the previous step. It will then upload your SSH public key to 
Heroku.

Then in the application root directory, execute the command:

      heroku create --stack cedar

This will also prompt for the Heroku credentials, and then create a Heroku app. It will also tell
you what address the app can be found in on the web (http://something-something-something.heroku.com).


From then on, you can always install the newest version of your app to Heroku by executing:

      git push heroku master

Note that this will push the latest commit you made to Git, not the contents of your working directory, so commit first to see the changes!

You should also run your database migrations on Heroku whenever you have database changes. This is at least true for your first deployment:
  
      heroku run rake db:migrate

If you have errors or other problems with the app running in Heroku, you can look at what's going on the server log:

      heroku logs


You'll find more information here: http://devcenter.heroku.com/articles/rails3
