![Paladin Cloud - We are improving documentation And moving them to a new location](https://paladincloud.io/wp-content/uploads/2023/07/Screenshot-2023-07-03-at-2.39.24-PM.png)
View the new home for [Paladin Cloud Documentation](https://paladincloud.io/docs/)
----

----
### Setup the development environment
You need to set up your development environment before you can do anything.

Install Node.js® and npm if they are not already on your machine.

Then install the Angular CLI globally. You can install angular cli using npm:

```
npm install -g @angular/cli@1.6.8
```
Then install Bower globally. You can install Bower using npm:

```
npm install -g bower
```
*Great, your base setup is done!*

### Setup Web app<br/>
If you are doing this setup, we can assume you have already cloned the repository.

Go to ```webapp``` folder from your terminal/console and run the following commands to install node and bower modules

```
npm install
bower install
```

You are now ready to start the application.

Before we proceed to running the application, one last check, look at the application [configuration](https://github.com/paladincloud/rev1/blob/master/webapp/src/config/configurations.ts) and ensure required configurations have values, optional configuration can be skipped for now.

Check the details about each configuration value [here](https://github.com/paladincloud/blob/wiki/UI-Configuration)

Let's start the application!

### Development server
Run ```ng serve``` for a dev server. Navigate to ```http://localhost:4200/```. The app will automatically reload if you change any of the source files.

### Build
Run ```ng build --env={{environment}} --output-hashing=all``` to build the project. The build artifacts will be stored in the ```dist/``` directory.

```environment``` in above command could be ```dev/stg/prod```. These values belong to different environment files: ```dev``` corresponds to ```environment.ts```, ```stgcorresponds``` to ```environment.stg.ts```, and ```prod``` to ```environment.prod.ts```

### Running end-to-end tests
Run ```ng e2e``` to execute the end-to-end tests via [Protractor](http://www.protractortest.org/).

### Code scaffolding
Run ```ng generate component component-name``` to generate a new component. You can also use ```ng generate directive|pipe|service|class|guard|interface|enum|module```.
