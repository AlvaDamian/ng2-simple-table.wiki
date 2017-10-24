# Installation
Install this library via npm:

    npm i --save ng2-simple-table

# Import the module

Import 'Ng2SimpleTableModule' on your root module:

    import { Ng2SimpleTableModule } from 'ng2-simple-table';

    @NgModule({
      imports: [
        ...,
        Ng2SimpleTableModule.forRoot(),
        ...
        ],
      declarations: [...],
    })
    export class AppModule {}

Import 'Ng2SimpleTableModule' on any of your modules that needs it, but without calling the method 'forRoot()'.

# Globals configuration

There are some injectables (angular injectables) that work as global configuration for every table. Each of these injectables are under 'ng2-simple-table/config':

* Ng2STCSSConfiguration: Holds CSS classes to use on html tags like \<table\>, \<input\>, etc.
* Ng2STStringConfiguration: Holds some global strings like filter placeholders or the 'loading' message.

Inject those on your AppComponent and use the available methods to configure all the tables:

    import { Ng2STCSSConfiguration, Ng2STStringConfiguration } from 'ng2-simple-table/config';
    @Component({...})
    export class AppComponent {
    
      constructor(
        cssConfig: Ng2STCSSConfiguration,
        stringConfig: Ng2STStringConfiguration
      ) {
        // Do some configurations
      }
    }