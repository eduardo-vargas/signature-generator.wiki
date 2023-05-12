## Part 1 - General architecture:
In this initial part we declare some terms that we should be sort of familiar with by now


<img src="https://github.com/evargast/signature-generator/assets/52969178/b4b8204d-c026-4ade-aeb4-d9ca941f753e" align="right" width="600px"/>

* [Entry ](https://v4.webpack.js.org/configuration/entry-context/#entry)- the entry point for our application, in our case `index.tsx`

* [Output file ](https://v4.webpack.js.org/configuration/output/#outputfilename)(filename below) - bundle.js will be the entry point for the bundled application; if multiple JS chunks are created, this entry-point will decide which chunk to load when
  * [Contenthash](https://webpack.js.org/guides/caching/) keeps track of changes in that bundle - if all the files stay the same, the hash shouldn't change. If any file changes the hash will change, updating bundle.js. In best practice, chunks with the same hash are cached and only the new ones are downloaded when the user loads the app, reducing the network payloads that the client has to download.

* **Modules** informs webpack where to load libraries and components from

* [TsconfigPathsPlugin](https://www.npmjs.com/package/tsconfig-paths-webpack-plugin) - this plugin links the [Typescript aliases defined in the tsconfig](https://github.com/evargast/signature-generator/blob/main/tsconfig.json#L21-L25) with Webpack. The aliases let us import components via clean paths `components/*` instead of having to use the complete path `../../components/`. Webpack needs to know about the alias path mapping in order to process files correctly. 

* [Extensions](https://v4.webpack.js.org/configuration/resolve/#resolveextensions) - tells the bundler which files it is responsible for, if a file extension is needed within the app that's not within the webpack configuration, it will throw an error as it will not know how to process that file.


## Part 2 - Loaders
Loaders! We've been talking about loaders for so long, lets take a look at what they actually look like

<img src="https://github.com/evargast/signature-generator/assets/52969178/dd435edc-fb4b-42ec-89a2-9983225b65ed" align="right" width="600px"/>

[Module.rules](https://webpack.js.org/configuration/module/#modulerules) is where we define all the conditions for how our bundler will process the application. Every rules has two core concepts

[Test](https://webpack.js.org/configuration/module/#condition) - this is a regex string to target file extensions, if the file extension matches what's on the rule test condition, then it will go into the use part of the rule to figure out how to interpret the file.

* [Use](https://webpack.js.org/configuration/module/#ruleuse) - here we tell the bundler which loader to use!
  * You can pass parameters or specific configurations as we see on the first jsx loader and the images loader
  * You can [chain loaders](https://webpack.js.org/concepts/loaders/#loader-features)!
    * If you pass an array of loaders like in css or svgs the loaders are used from right to left, the output of one loader will be passed to the next one until it gets to the first loader in the array 

      Why would we want this, can we have some examples??

      * CSS
        1. [css-loader](https://webpack.js.org/loaders/css-loader/#root) interprets all css files, resolves any dynamic imports or links, compresses the css and turns it into JS strings
↓
        2. [style-loader](https://webpack.js.org/loaders/style-loader/#root) reads the JS strings and turns them into <style> tags that will be injected into the components that use the css (getting rid of .css files completely, once the user downloads the bundle it's ready to roll, no need to import style files)


## Part 3 - Plugins
Ok, we're almost done, this is the last part!!!
<img src="https://github.com/evargast/signature-generator/assets/52969178/2f36b10f-5f9a-4727-8481-26367f7d6fcf" align="right" width="600px"/>

[Plugins](https://webpack.js.org/concepts/plugins/#root) - this will handle everything else related to the bundling of the application that is out of scope for the loaders!

* [CleanWebpackPlugin](https://www.npmjs.com/package/clean-webpack-plugin) - cleans the output directory before saving the contents of the new build to prevent having old files in our current build

* [HTMLWebpackPlugin](https://webpack.js.org/plugins/html-webpack-plugin/) - will use our template `./public/index.html` and inject the links to the bundles to get the web application prod-ready

<br clear="right"/>

***

<p align="center">
THAT'S IT! YOU DID IT, YOU READ IT ALL, THANKS FOR DOING THAT 🍻
</p>
