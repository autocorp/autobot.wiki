# Creating a Hubot script

## Basic

Hubot will load any scripts in the scripts directory. Here's a very basic example:
```
cat <<EOF > scripts/example.coffee
module.exports = (robot) ->
   robot.hear /badger/i, (msg) ->
     msg.send "Badgers? BADGERS? WE DON'T NEED NO STINKIN BADGERS"
EOF
```

## Advanced

You can share scripts with others by packaging them using git and npm.

Lets look at an example:
```bash
# create a new repo for your script
git clone git@github.com:autocorp/hubot-script-autoworld.git
cd hubot-script-autoworld

# install yeoman's hubot-script scaffolding
npm install -g yo generator-hubot

# create the scaffolding
yo hubot-script
```

# Creating a node package from your Hubot script

Make sure you set some npm config:
```
npm set init.author.name "Your Name"
npm set init.author.email "your.name@email.com"
npm set init.author.url "http://your-site.net"
```

Create an account on npm with `npm adduser`.

Let npm configure your package.json file with `npm init`.

Run `npm test` to execute your test cases.

When you're ready `git tag 0.1.0` and `git push origin master --tags` to push the latest up to github.

## Install your node package locally
Install package gobally `npm install . -g` then check it's installed `npm ls -g | grep -i hubot`.

## Publish your node module
Publish your module `npm publish` and the world is now ready for you!

## Install your node package directly from github
npm install git://github.com/autocorp/hubot-script-autoworld.git
npm install git://github.com/autocorp/hubot-script-autoworld.git#0.0.1

## Install your node package from npm

Install via npm `npm install hubot-script-autoworld`.

You can make updates by running  `npm version` then `npm publish`.