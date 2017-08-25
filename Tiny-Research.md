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

## Why is my ember-cli command exiting, even though a child process is still running?
A node process will exit automatically when there's nothing left to do - no timers schedules, no I/O waiting to complete, no child processes. So, an executing child process created with `child_process.spawn` should keep a node process alive - unless it exits with `process.exit` or receives an external termination signal.

It turns out ember-cli just calls `process.exit` when it thinks a command is finished. There's a well defined execution process for commands, and plenty of places you can just return a Promise to have the cli wait, so the solution was just to do that, instead of trying to rely on Node's self-termination behavior.

The offending `process.exit` is [here](https://github.com/ember-cli/ember-cli/blob/38f7a7307bf2fd0b857949b727b37f484f2e9a75/bin/ember#L40)

## Does `yarn list` work when dependencies aren't actually installed?
If there's a `yarn.lock` - yes. If not - no, it says there's no `yarn.lock`.

What about `npm ls`? No, it drops a big red UNMET DEPENDENCY message on you.

## Does the 'close' event not fire on node child processes, when they inherit their parent stdio?
No, it does fire. Not quite sure why. I guess child stdio streams are maybe some sort of wrapper around stuff? So they can close without the parent's streams closing?
Here's a test script:
```js
const {spawn} = require('child_process');
let p = spawn('echo', ['hello'], {stdio: 'inherit'});
p.on('close', ()=> console.log('close'));
p.on('exit', ()=> console.log('exit'));
setTimeout(()=>{}, 1000);
```
You see 'hello', then 'exit', then 'close', then a second later the command completes.

## I want to poke around in a container that has stopped, to see if it did what I wanted it to
### Can I just start the container with a new command?
Seems like no.
### Can I commit the container, then just run from the new image?
Well, you won't have the same mounts unfortunately. And maybe not networks either? Or any flags you passed into the original run command?