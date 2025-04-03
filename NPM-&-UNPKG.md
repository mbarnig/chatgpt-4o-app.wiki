# NPM
[npm](https://docs.npmjs.com/about-npm) is the world's largest software registry. Open source developers from every continent use npm to share and borrow packages, and many organizations use npm to manage private development as well.

npm consists of three distinct components:

    the website
    the Command Line Interface (CLI)
    the registry

Use the [website](https://npmjs.com/) to discover packages, set up profiles, and manage other aspects of your npm experience. For example, you can set up [organizations](https://www.npmjs.com/features) to manage access to public or private packages.

The [CLI](https://docs.npmjs.com/cli/npm) runs from a terminal, and is how most developers interact with npm.

The [registry](https://docs.npmjs.com/misc/registry) is a large public database of JavaScript software and the meta-information surrounding it.

#UNPKG
UNPKG is a fast, global content delivery network for everything on [npm](https://www.npmjs.com/) . Use it to quickly and easily load any file on npm using a URL like: `https://unpkg.com/:package@:version/:file`.   
* :package is the name of the package on npm
* :version is the version of the package
* :file is the path to a file in the package   
UNPKG is an [open source project](https://github.com/unpkg) from [@mjackson](https://x.com/mjackson). UNPKG is not affiliated with or supported by npm in any way.

# NoBuild Apps  
UNPKG is ideal for loading dependencies in apps that run entirely in the browser without a build step. You can load [JavaScript modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules) from UNPKG directly in your HTML using an [import map](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script/type/importmap).

# Metadata API
UNPKG serves metadata about the files in a package when you append ?meta to any package root or subdirectory URL.    
For example:    
* [unpkg.com/react-router@7.3.0/?meta](https://unpkg.com/react-router@7.3.0/?meta)
* [unpkg.com/react-router@7.3.0/dist/?meta](https://unpkg.com/react-router@7.3.0/dist/?meta)