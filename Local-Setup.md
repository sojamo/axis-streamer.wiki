## Download


### Version 0.3.1

Download version [0.3.1](https://github.com/sojamo/axis-streamer/releases/tag/0.3.1) from the [release](https://github.com/sojamo/axis-streamer/releases) section: [axis-streamer-0.3.1.zip](https://github.com/sojamo/axis-streamer/releases/download/0.3.1/axis-streamer-0.3.1.zip).

After download is complete, use a Terminal and cd into folder _axis-streamer-0.3.1_. From here change directory to `cd axis-streamer` and call `yarn` to install node modules. This requires node.js and yarn to be installed, see [install-command-line-tools](https://github.com/sojamo/axis-streamer/tree/master#install-command-line-tools) for more details.

After packages are installed, call `yarn run with help` to list options to run axis streamer. For example `yarn run with --mode load` will run axis-streamer with default settings and will load 2 .bvh files from folder _external → storage → bvh_. 

To use custom setting files, run `yarn run with --mode load --settings settings-template.json` which will load the settings from _external → storage → settings → settings-template.json_

To view the .bvh data in action, go to http://localhost:5080





