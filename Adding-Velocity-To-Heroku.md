# These are the steps I took to create and add this app to Heroku
1. Registered for a Heroku Account- https://signup.heroku.com/
1. In the terminal, typed "heroku create velocity-component-tracker"  This asks you to log into Heroku on the webpage, then creates the app for you.  It also adds the remote destinations, which you can check by typing "git remote -v"
1. I then tried to push the code to Heroku "git push heroku master" - which failed.  I could see in the Heroku activity logs the error was "Error: postcss-svgo: TypeError: Cannot set property 'multipassCount' of undefined"
1. I tried installing svgo : "yarn add svgo@1.3.0"
1. I've added two components to the Heroku app in the settings tab.  Node.js and Ruby.
1. It's now had a proper fit about there being a package-lock.json and a yarn.lock as it doesn't know which to use.  I've deleted them both and am trying again.
1. Ok, it's now got a lot further through the deploy.  Currently falling over with "npm ERR! Cannot read property 'match' of undefined"
1. Tried adding " "heroku-prebuild": "npm install --production=false"," so see if it deploys as Dev 
1. Last try, going to delete the package.lock.json and see what happens

Well it deployed ok, and everything looks nice until you actually go to the URL.  Then it breaks.  Pretty sure it's because its starting up with an 'npm start' rather than a 'rails s'.  So basically running the rails back end not the React server

One for tomorrow me thinks 

Ok so I couldn't go to bed with it broken.  I rearranged the build packs in the app to have node.js at the top, redeployed and it seems to have worked.

1. There is no PG database on Heroku yet, so I'm running the pg:create and pg:migrate from the Heroku console... this doesn#t work....
1. I've added Postgresql to the Heroku as an add on.  Now need to figure out how to add the database

## https://velocity-bike.herokuapp.com/

```
production:
  <<: *default

  # Production depends on precompilation of packs prior to booting for performance.
  compile: true

  # Extract and emit a css file
  extract_css: false

  # Cache manifest.json for performance
  cache_manifest: true
```


