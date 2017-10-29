# Instructions:

So... lets start!

1. if you want the latest patches you can either: Download every build from my [Jenkins CI server](https://artuto.me:8080/) or clone this repository and build by yourself very jar. If you want the stable version you can go to Releases > And download the latest one (but Jenkins builds are stable too).

1-a. Cloning the repo and builiding the jar by yourself:

See below.

2. Fill your config file `config.yml.sample` and rename it to `config.yml`.

3. Run the bot using `java -jar Endless-X.X.X.jar` (Replace X.X.X with your version number).

4. Tada! You now have running your own instance of Endless, if you need help don't heistate to visit my server.

## Creating your own JAR:

### Things you'll need:

- Maven 
- Time
- Git installed

### How to create the JAR:

* First git clone this repository: `git clone https://github.com/ArtutoGamer/Endless.git`
* Then, enter the folder called `Endless`
* Now run this command: `mvn install` and wait until the jar is done (When the screen says `BUILD SUCCESS`)
* Navigate to your `target` folder and you'll find a JAR file named `Endless-X.X.X.jar`, where X.X.X is the version number.