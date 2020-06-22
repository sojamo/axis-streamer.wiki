Settings can be used to customise axis-streamer. Settings files are located inside folder _external → storage → settings_.  Since folder external lives outside the axis-streamer folder, the external folder structure must be created (manually), please follow the instructions outlined in the main [readme](https://github.com/sojamo/axis-streamer/blob/master/README.md#installation) file.

A template file (**settings-template.json**) can be found inside the [assets](https://github.com/sojamo/axis-streamer/tree/master/assets) folder and can be copied over to _external → storage → settings_. Inside the assets folder you may notice file **test.bvh**, do copy file **test.bvh** to _external → storage → bvh_.

``` json 
{
  "label": "settings-template",
  "general": {
    "osc": {
      "port": 5000,
      "address": "0.0.0.0"
    },
    "freq": {
      "update": 20,
      "broadcast": 100
    },
    "external": {
      "dir": "../external/"
    }
  },
  "load": {
    "files": [
      {
        "active": true,
        "id": 2,
        "filePath": "storage/bvh/test.bvh",
        "label": "a-file"
      }
    ]
  },
  "streams": [
    {
      "active": true,
      "id": 1,
      "address": "127.0.0.1",
      "label": "local",
      "type": "axis-neuron"
    }
  ],
  "server": {
    "web": {
      "path": {
        "public": "public/",
        "app": "../external/app/"
      },
      "port": 5080
    }
  },
  "broadcast": {
    "osc": [
      {
        "active": true,
        "address": "127.0.0.1",
        "port": 5001,
        "format": "xyz",
        "label": "local-5001"
      }
    ]
  }
}

```
## Breakdown of json file

### Label

Settings can be labeled. The label will be logged to the console when axis-streamer is started. 

``` json 
{
  "label": "settings-template"
}
```

### General

Section _general_ contains osc settings to set the address and port number for the OSC server. The freq settings are used for internal updates to set internally update the model of the incoming body streams and bvh data **general.freq.update**, the broadcast frequency is reflected in the settings for **general.freq.broadcast** and determines the frequency in millis at which network packets are sent.

``` json
{ 
  "general": {
    "osc": {
      "port": 5000,
      "address": "0.0.0.0"
    },
    "freq": {
      "update": 20,
      "broadcast": 100
    },
    "external": {
      "dir": "../external/"
    }
  }
}
```

### Load

Section load contains a list of bvh files that can be loaded when axis-streamer launches. Files can be listed inside **load.files** and can be enabled or disabled by the setting of active **load.files[n].active**. Each file must have a unique id **load.files[n].id** by which it is identified later when broadcasting state and changes.


``` json
{
  "load": {
    "files": [
      {
        "active": true,
        "id": 2,
        "filePath": "storage/bvh/test.bvh",
        "label": "a-file"
      }
    ]
  }
}
```

### Streams
Section streams contains details about incoming data streaming from another application eg. Axis Neuron. Streams can be enabled and disabled by setting the active flag accordingly. Each stream requires a unique numeric id by which it is then identified when data is broadcasted.

``` json
{ 
  "streams": [
    {
      "active": true,
      "id": 1,
      "address": "127.0.0.1",
      "label": "local",
      "type": "axis-neuron"
    }
  ]
}
```
### Server

By default axis streamer launches a Web Server (at default port 5080) which can be used to observe the changes that are streaming in or are read from file. The website files are stored inside folder public (which is part of the repo) and in addition an external folder which can be accessed in the browser at eg. http://localhost:5080/app or any other sub-folder as defined by **server.web.path.app**

``` json
{
  "server": {
    "web": {
      "path": {
        "public": "public/",
        "app": "../external/app/"
      },
      "port": 5080
    }
  }
}
```

### Broadcast

Section broadcast describes the remote destinations to which streams should be broadcasted to. Currently these destinations should be listening for OSC (over UDP) messages.

* **active** enable or disable destination
* **address** the destinations IP address
* **format** which type of data should be broadcasted (xyz for absolute position and xyzuvw for absolute position and rotation)
* **label** to textually identify destination 
* **split** data values by default are broadcasted packed into one message, if however each data point should be sent as individual values eg. a requirement for receiving OSC in Unreal Engine, then split should be set to true (default is false). 
* **range** By default all joints of a body (see [BvhConstants](https://github.com/sojamo/axis-streamer/blob/master/src/bvh/BvhConstants.js)) will be broadcasted. If however only a selection should be broadcasted, these must be listed under range. 
* **requestById** In case of many streams exist at the same time, identify the streams you want to receive by adding the id of a stream to the requestById array.
* **port**  the destination's listening port.

``` json
{
  "broadcast": {
    "osc": [
      {
        "active": true,
        "address": "127.0.0.1",
        "port": 5001,
        "format": "xyz",
        "label": "local-5001",
        "split": true,
        "range": ["Head", "Hips"],
        "requestById": [1,2]
      }
    ]
  }
}
```