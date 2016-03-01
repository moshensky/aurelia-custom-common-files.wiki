Welcome to the aurelia-custom-common-files wiki!

Implement with typescript 
* jspm install aurelia-custom-common-files=github:moshensky/aurelia-custom-common-files
* jspm install select2
* jspm install Eonasdan/bootstrap-datetimepicker
* jspm install aurelia-framework
* jspm install aurelia-validation
* jspm install jquery
* jspm install moment

check you have all packages according to 
https://github.com/moshensky/aurelia-custom-common-files/blob/master/package.json

insert this in your configure function 
aurelia.use.plugin('aurelia-custom-common-files');

or for example
  aurelia.use
    .standardConfiguration()
    .developmentLogging()
    .history()
    .plugin('aurelia-custom-common-files')
