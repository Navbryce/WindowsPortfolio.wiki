# Creating your Portfolio Site with Heroku: The Basics
Read this page to learn how to use Heroku to create your portfolio site for free.

1. Fork the repository and customize it (follow guides on other pages)
2. Go to [Herkou](https://www.heroku.com/) and create an app (you can use any name)
3. Go to the dashboard of the app and switch the *Deploy* tab. The URL should look something like: `https://dashboard.heroku.com/apps/{{app name}}/deploy/heroku-git ` where {{app name}} is the name of the app
4. Under the deployment section, click on *Connect to GitHub*
5. Login and select the forked portfolio repository
6. An *Automatic deploys* section should appear. Choose the branch you want to build the project off of (probably master). Then click *Enable Automatic Deploys*. Now every time you commit to the branch you selected, the Heroku app will rebuild using the updated source.
7. Click deploy branch. Wait for the build complete (might take around 10 minutes)]
8. Access your app at `https://{{app name}}.herokuapp.com/` where {{app name}} is the name of the app

# Creating your Portfolio Site with Heroku: Keep your Portfolio Loading Fast
Basic Heroku is a free service, so to save money the site will uncache your app if it isn't regularly accessed. In other words, every now and then it will take a VERY long time for the site to load because Heroku needs to "spin up" the app back onto its servers. Luckily, there's a way to keep your app **constantly** cached.

1. Go to the resources tab of the app's dashboard. The URL should look something like: `https://dashboard.heroku.com/apps/{{app name}}/resources` where {{app name}} is the name of the app
2. **More coming soon** 

# Adding a Custom Domain
Read this [Heroku article](https://devcenter.heroku.com/articles/custom-domains)