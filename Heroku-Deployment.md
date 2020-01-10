Deploying your app to Heroku!

Assuming you have already made a Heroku account and set up your command line interface.. follow these directions to deploy a sample application.

1. Clone the sample repo into your local

git clone https://github.com/heroku/node-js-getting-started.git (Links to an external site.)

2. cd into new folder

cd node-js-getting-started
3. Create the application

heroku create
4. Deploy your code

git push heroku master
5. Ensure that an instance of the app is running

heroku ps:scale web=1
     You will see.. Scaling dynos... done, now running web at 1:Free

6. Open in browser

heroku open
7. View logs: after entering this command, watch your command line to see changes when an event happens on your deployed app.

heroku logs --tail