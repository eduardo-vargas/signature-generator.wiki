## Part 1 - General architecture:
In this initial part we declare some terms that we should be sort of familiar with by now


<img src="https://github.com/evargast/signature-generator/assets/52969178/b4b8204d-c026-4ade-aeb4-d9ca941f753e" align="right" width="600px"/>

* [Entry ](https://v4.webpack.js.org/configuration/entry-context/#entry)- the entry point for our application, in our case `index.tsx`

* [Output file ](https://v4.webpack.js.org/configuration/output/#outputfilename)(filename below) - bundle.js will be the entry point for the bundled application; if multiple JS chunks are created, this entry-point will decide which chunk to load when
  * [Contenthash](https://webpack.js.org/guides/caching/) keeps track of changes in that bundle - if all the files stay the same, the hash shouldn't change. If any file changes the hash will change, updating bundle.js. In best practice, chunks with the same hash are cached and only the new ones are downloaded when the user loads the app, reducing the network payloads that the client has to download.

* **Modules** informs webpack where to load libraries and components from

* [TsconfigPathsPlugin](https://www.npmjs.com/package/tsconfig-paths-webpack-plugin) - this plugin links the [Typescript aliases defined in the tsconfig](https://github.com/evargast/signature-generator/blob/main/tsconfig.json#L21-L25) with Webpack. The aliases let us import components via clean paths `components/*` instead of having to use the complete path `../../components/`. Webpack needs to know about the alias path mapping in order to process files correctly. 

* [Extensions](https://v4.webpack.js.org/configuration/resolve/#resolveextensions) - tells the bundler which files it is responsible for, if a file extension is needed within the app that's not within the webpack configuration, it will throw an error as it will not know how to process that file.

