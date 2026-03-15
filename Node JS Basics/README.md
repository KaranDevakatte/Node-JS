# Node JS
It is a Javascript Runtime Environment
It is used for server side programming.
//outside browser js can be runned with the help of js

node -v
//version of node

node
//gives window to execute js commands
.exit

# Node files
node fileName.js
//to execute the js file using node

# Process in Node
process.argv
//to take input from command line

# Export in files
//when we want to require some info from files present in same directory or folder
module.export //object module.export is an object also it returns an empty object when nothing is exported
require("./filename");

# Export in Directories
//but when we want to access/require some info from files of other directory than we actually create a index.js file in that other directory there we require the info from files and there itself we export the info. so when our current directory want to access some info from other directory it will search for index.js file and requires everything that file is exporting.

# NPM (Node Package Manager)
package is pre written code which we can use to build our own projects and all. for example express is an package which will be used for server side programming.

npm

# Installing Packages
npm install <-package name->

# node_modules
The node_modules folder contains every installed dependency for your project.

# package-lock.json
It records the exact version of every installed dependency, including its sub-dependencies and their versions.

jab bhi packages ko require kiya jaata hai tab ./ likhne ki jarurat nhi hoti.

# package.json
package.json ke paas bhi saari information hoti hai jaise ki dependencies and all.

consider karo ki kabhi node_modules waali file delete hogayi tho usse easily firse download kiya jaa sakta hai agar hamare paas package.json waali file ho tho. 

sirf ye command likho
npm install

abhi agar hum apna khud ka project build kar rahe hai so create a new directory fir waha package.json file add karne ke liye we can write
npm init

# Global Installation
npm install -g <-package name->
npm link <-package name->

# require vs import
import {sum} from "./math.js"

We can't selectively load only the pieces we need with require but with import, we can selectively load only the pieces we need, which can save memory.

Loading is synchronous for 'require' but can be asynchronous for 'import'.
export 
package.json : type : "module"
import {sum} from "./filename"