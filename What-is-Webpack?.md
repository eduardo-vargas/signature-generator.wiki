## Webpack overview
Webpack is a bundler! Webpack is extremely flexible and we can pass it different configurations for different scenarios. The main thing we need to pass Webpack are the loaders, we need to tell it exactly how we want it to interpret the files as it traverses through our repo.

![image](https://github.com/evargast/signature-generator/assets/52969178/5d9ae423-0621-43b9-9426-926cc8d1a046)

## Different configurations??
At the end of the day, Webpack is another command you can run within the repo, if you look into the package.json, we have lines that look like this `webpack --config configurationFile.js`
If we wanted to have different configuration files we could do something along the lines of
```bash
webpack --config devConfig.js

webpack --config prodConfig.js
```
And webpack will start bundling according to those settings, kinda cool!

## Different configurations examples
Most common web applications have a setup that looks like this: 

* **webpack.common.js** - this one contains all the common configuration, such as entry file, output directory, output file and loaders. All of these configurations live here since whether it's production or local development, we want files to be interpreted the same, the other configurations extend this one.

* **webpack.dev.js** - for local development, spins up the local server that will host the files and sets up the mode to development. Development mode does quick builds with low compression for better / faster development experience

* **webpack.prod.js** - does not spin up a local server, configured for an optimized build (more tree-shaking, more compression, less source-maps)


***

Continue to [Deep Dive into our config →](https://github.com/evargast/signature-generator/wiki/Deep-Dive-into-our-config)