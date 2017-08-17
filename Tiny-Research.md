# Tiny Research
I do a ton of minuscule little research projects while I'm working. How does this thing work? Can I do this? Sometimes I forget a while later, and that's frustrating, so I thought I'd write them down somewhere.

## How can I get just the docker client into a docker image?
Seems like the best way to do it is to download the binary distribution of docker, as described [here](https://docs.docker.com/engine/installation/linux/docker-ce/binaries/). It contains the engine as well as the client, but you can just copy `docker` (the CLI) into your PATH. So, add this to your Dockerfile:
```
# Install the docker client only
# See https://docs.docker.com/engine/installation/linux/docker-ce/binaries/
RUN curl "https://download.docker.com/linux/static/stable/x86_64/docker-17.06.0-ce.tgz" > docker-17.06-ce.tgz &&\
    tar -xzf docker-17.06-ce.tgz &&\
    cp docker/docker /usr/local/bin &&\
    rm -rf docker-17.06-ce.tgz docker
```

## How does ember-cli know to serve your app in an app folder, but your dummy app in an addon folder?
It actually doesn't automatically detect this or anything. When you _generate_ an addon, the `ember-cli-build.js` that's generated for it is different than the one for an app.
App:
```
const EmberApp = require('ember-cli/lib/broccoli/ember-app');
module.exports = function(defaults) {
  let app = new EmberApp(defaults, {});
  return app.toTree();
};
```
Addon:
```
const EmberAddon = require('ember-cli/lib/broccoli/ember-addon');
module.exports = function(defaults) {
  let app = new EmberAddon(defaults, {});
  return app.toTree();
};
```