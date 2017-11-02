Setting up an Angular Application

http://onehungrymind.com/build-a-simple-website-with-angular-2/

https://www.tektutorialshub.com/angular-webpack-tutorial/

The Setting up and angular Application requires the following steps

1. Create an Application folder
2. Create package.json configuration file
3. Installing Dependencies
4. Create the Component
5. Create the root module
6. Bootstrap our application
7. Create the index.html
8. Configure our Application
9. Run the application

1. mkdir <angular_project_name> 
   cd <angular_project_name>

2. Run the following command to create the package.json file
** npm init -f **

3. Installing Dependencies
   
a. Installing Angular libraries - Run the following command from the command prompt to install the Angular 
   components.
   **npm install @angular/common @angular/compiler @angular/core @angular/forms  @angular/http 
   @angular/platform-browser @angular/platform-browser-dynamic  @angular/router --save**

b. Installing third party libraries - 
  ** npm install core-js rxjs zone.js --save**

c. Installing Development Dependencies
   The development dependencies are those libraries, which required only to develop the application.
Our Angular application needs Typescript. Webpack module, loaders,  plugins, and tools for testing the app etc.

i. Typescript - 
**npm install typescript --save-dev**
ii. Typings - 
**npm install @types/node @types/jasmine --save-dev**
iii. Webpack - 
**npm install webpack webpack-dev-server webpack-merge --save-dev**
iv. Webpack loaders - 
**npm install angular2-template-loader awesome-typescript-loader css-loader file-loader html-loader null-loader raw-loader style-loader to-string-loader --save-dev**
v. Webpack plugins - 
**npm install html-webpack-plugin webpack-merge extract-text-webpack-plugin --save-dev **
vi. Other dependencies - 
** npm install rimraf --save-dev **
vii. Testing tools - 
**npm install jasmine-core karma karma-chrome-launcher karma-jasmine karma-sourcemap-loader karma-webpack --save-dev **

**NOTE** : 
The –save option ensures that these libraries are saved to package.json file
The –save-dev option ensures that these are installed as development dependencies

4. Create the Component

Under the root folder of our application create folder called src. Under src create a folder called app.
Create app.component.ts
<angular_project_name>/src/app/app.component.ts

import { Component } from '@angular/core';
import '../assets/css/styles.css';
 
@Component({
    selector: 'my-app',
    templateUrl: './app.component.html',
    styleUrls: ['./app.component.css']
})
 
export class AppComponent { }

**************************
Create app.component.html
<angular_project_name>/src/app/app.component.html

<main>
    <h1>Hello from Angular Application with Webpack</h1>
    <img src="../assets/images/angular.png">
</main>

Create app.component.css
<angular_project_name>/src/app/app.component.css

main {
    padding: 1em;
    font-family: Arial, Helvetica, sans-serif;
    text-align: center;
    margin-top: 50px;
    display: block;
}

** NOTE** : 
The selector tells angular, where to display the template. In the example above selector is “’my-app’”. The angular  whenever it encounters the above tag replaces it with the template


5. Root Module

The Angular follows the modular approach, the application development. Every Angular application must have one module known as root Module. We will name it as app.module.ts. Create the file with the name app.module.ts under the folder src/app

app.module.ts
<angular_project_name>/src/app/app.module.ts

import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { AppComponent } from './app.component';
@NgModule({
    imports: [
        BrowserModule
    ],
    declarations: [
        AppComponent
    ],
    bootstrap: [ AppComponent ]
})
export class AppModule { }

** NOTE ** : 
The @ngModule Metadata above has three fields. **declarations, imports & bootstrap **

* Imports Metadata tells the angular list of other modules used by this module.
* Declaration Metadata lists the components, directives, services etc that are part of this module.
* Bootstrap Metadata identifies the root component of the module. When Angular loads the appModule it looks for bootstrap Metadata and loads all the components listed here. We want our module to load AppComponent , hence we have listed it here


6. Bootstrapping our root module
The Next step is to ask the Angular to load the AppModule when the application is loaded. To do need to create main.ts file

Create main.ts in the src folder
<angular_project_name>/src/main.ts

import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { enableProdMode } from '@angular/core';
 
import { AppModule } from './app/app.module';
 
if (process.env.ENV === 'production') {
  enableProdMode();
}
 
platformBrowserDynamic().bootstrapModule(AppModule);

First, we import platformBrowserDynamic library. This library contains all the functions required to bootstrap the angular application. Next, we import our AppModule. Finally, we invoke bootstrapModule method of platformBrowserDynamic library to bootstrap our AppModule


7. Create the index.html
<angular_project_name>/src/index.html

<!DOCTYPE html>
<html>
  <head>
    <base href="/">
    <title>Angular With Webpack</title>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
  </head>
  <body>
    <my-app>Loading...</my-app>
  </body>
</html>

Create the folder src/assets/css and copy the styles.css to it.
<angular_project_name>/src/assets/css/styles.css

body {
    background: #0147A7;
    color: #fff;
}

create the folder assets/images under src for images.

8. Configuring Our Application

we need to configure Typescript, Typings and Webpack libraries.

Create the file tsconfig.json in the src folder
<angular_project_name>/src/tsconfig.json

{
  "compilerOptions": {
    "target": "es5",
    "module": "commonjs",
    "moduleResolution": "node",
    "sourceMap": true,
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "lib": [ "es2015", "dom" ],
    "noImplicitAny": true,
    "suppressImplicitAnyIndexErrors": true,
    "typeRoots": [
      "../node_modules/@types/"
    ]
  },
  "compileOnSave": true,
  "exclude": [
    "node_modules/*",
    "**/*-aot.ts"
  ]
}

WEBPACK bundle
1. main.ts
2. polyfills.ts
3. vendor.ts

In the first bundle, we add all our application code like components, service, modules etc. We call it as an app. We do not have to create a separate file to that. Our main.ts file will be the starting point for this bundle.

# **Upto Configuration everything works fine...**