## General structure
* save all scripts in a /src folder.
* the folder /dist will get created automatically, don't save anything in there!
* we use the web application bundler [parcel](https://parceljs.org/). Parcel minimises our code, supports modular thinking and makes it possible to live update as we make changes to the code. 


### Some conventions
* use camelCase for JavaScript variables.
* create a new file for every function that you write. 
Due to parcel, we can use `export default (parameter1, parameter2)` and `import randomNumber from './js/randomNumber';`
* whenever possible, use arrow functions.