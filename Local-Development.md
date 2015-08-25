# Creating your development environment

_We're assuming you've already got all the required software, you can check this by running `./bin/jeeves --check software`._

You can setup your local development environment by running `jeeves -r local`. Lets breakdown what's going on in each of the commands `jeeves` gives us:

- `docker-machine create -d virtualbox dev` will instruct docker-machine to create a Virtual Machine called `dev`. This will be used to house your Hubot container for local development of Hubot scripts.

- You'll then run `eval "$(docker-machine env dev)"` to make sure all your `docker-*` commands are targeted to your dev container.

- Finally, the `docker-compose build hubot && docker run -it --rm autobot_hubot:latest hubot` command will spin up a new Hubot container in your local `dev` Virtual Machine.

And here is what it looks like:
![local autobot development](https://github.com/autocorp/autobot/blob/master/docs/autobot-development.png)

# Tips

All the scripts from the `hubot-scripts` folder will be loaded for you (so you can place scripts in there while you're doing local development).

At this stage you should be at the `Hubot>` prompt, and the `badgers` demo script should be loaded for you. Try talking to Hubot, like this `Hubot> @hubot how do you feel about badgers`.

Hubot should respond with:
```
Hubot> @hubot how do you feel about badgers
Badgers? BADGERS? WE DON'T NEED NO STINKIN BADGERS
