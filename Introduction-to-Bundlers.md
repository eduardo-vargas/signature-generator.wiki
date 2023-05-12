## What do they do?

Most javascript / typescript applications will have multiple files (i.e. src/Component1, src/Component2), we do not want to serve the user hundreds of script tags to import each individual javascript file, right? That would be bunkers. So we use a bundler to turn all our files into compressed + merged versions of our files (bundled files) that we can serve to the users.

![image](https://github.com/evargast/signature-generator/assets/52969178/2b54fe25-60e9-4be6-bd3b-7f37f2cf7207)

## How do they work?
1. A bundler will have an entry file and and output file. The entry file will be used to navigate the repo kind of like a depth-first-search navigation. As it navigates all files it creates what's called a dependency graph (also known as dependency tree*)

2. Afterwards, it goes through the dependency graph, it checks the file type (i.e. js, ts, png, svg) and it decides which loader it needs to use for each file.

3. The loader interprets the file and uses the output file to decide where the interpreted version of the file will go.

![bundler](https://github.com/evargast/signature-generator/assets/52969178/b4f151e2-d1e4-48a8-9889-387eaa390403)

## Key terms:
* **Entry file:** point of entry for the bundler, usually the root of the application but you can have multiple entries if needed. Like if you are bundling two separate apps from within the same repo or if you want to force include a file and prevent tree-shaking from removing it (very rarely you will have more than one point of entry)

* **Loader:** an application that knows how to parse and interpret specific file types. For example Word would be a loader for .doc/.docx files

* **Output directory:** destination file where all the processed + minified files will go, traditionally named /build or /dist

* **Output file:** iff the output of the project has more than one file, the output file will act as the point of entry for the application; this file is traditionally called bundle.js or loader.js. If the application is bundled all into one file, this output file will be the whole application.

* **Chunks:** chunks are a way to optimize the load time of your application.
  * Files that will not change often can be extracted into their own chunks, these files can be cached thus whenever we release a new feature the user only loads the new chunks instead of re-downloading everything, the output file will handle the chunk loading process). Things that are commonly chunked are vendor files (third party files) for example Icons, ReactSpectrum or Lodash.

  * Files that you want to lazy load (load only when needed) will also be bundled into their own independent chunk.

* **Tree shaking:** after the bundler navigates the files, files that are not within the dependency tree (meaning it has no dependency or relation to other files) can me "shaken off" (removed) from the bundled application. Tree shaking is vital for bundle optimization, we only bundle and serve files that the user needs.

***

Continue to [What is Webpack →](https://github.com/evargast/signature-generator/wiki/What-is-Webpack%3F)