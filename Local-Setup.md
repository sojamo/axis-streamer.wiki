## Download


### Version 0.3.1

#### Download zip
Download version [0.3.1](https://github.com/sojamo/axis-streamer/releases/tag/0.3.1) from the [release](https://github.com/sojamo/axis-streamer/releases) section: [axis-streamer-0.3.1.zip](https://github.com/sojamo/axis-streamer/releases/download/0.3.1/axis-streamer-0.3.1.zip).

After download is complete, unzip the downloaded .zip file, then use a Terminal and `cd` into folder _axis-streamer-0.3.1_. 

#### Install dependencies
Inside folder _axis-streamer-0.3.1_ change directory to `cd axis-streamer` and call `yarn` to install all necessary node modules. This requires node.js and yarn to be installed, see [install-command-line-tools](https://github.com/sojamo/axis-streamer/tree/master#install-command-line-tools) for more details if you haven't installed those tools yet.

#### Run
After the packages are downloaded and installed, run `yarn run help` to print out a list of options in the terminal to start the axis streamer. For example `yarn run with --mode load` will run axis streamer with default settings <sup>1</sup> and will load two .bvh files from folder _external → storage → bvh_. 

To use custom settings files, run `yarn run with --mode load --settings settings-template.json` which will load the settings from _external → storage → settings → settings-template.json_ ([breakdown of Settings](https://github.com/sojamo/axis-streamer/wiki/Settings)).

#### Broadcast data
By default data is streamed via OSC to 127.0.0.1 and port 5001. Use openFrameworks, Processing, Touch Designer, etc. to read OSC on port 5001.

To view the .bvh data in action and animated, go to http://localhost:5080

--------------

<sup>1</sup> see [Settings.js](https://github.com/sojamo/axis-streamer/blob/master/src/Settings.js) and ([breakdown of Settings](https://github.com/sojamo/axis-streamer/wiki/Settings))



