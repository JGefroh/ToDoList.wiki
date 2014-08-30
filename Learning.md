[Writing Directives](https://www.youtube.com/watch?v=WqmeI5fZcho&list=TLbqzcAlPrQrOUW9aKuBq8NHsNIK2xz1-6)
* If you're writing more than one [$injector](https://docs.angularjs.org/api/auto/service/$injector) per application, you're doing it wrong.
* [$compile](https://docs.angularjs.org/api/ng/service/$compile) service traverses DOM, looks for all directives, and calls their compile function.
* link function creates all the bindings.
* [Content flash](http://en.wikipedia.org/wiki/Flash_of_unstyled_content) can be avoided by using [ngCloak](https://docs.angularjs.org/api/ng/directive/ngCloak).
* There's an auto-translation between camel case in JS and HTML dash-separator (camelCase vs camel-case). HTML is case insensitive.
* compile vs link
    - compile function doesn't have access to the scope, whereas link function does.
    - compile function gets executed once, whereas link function gets executed for every instance of a template.
    - compile function modifies template, link function does work of binding instance and template.
    - compile and link functions are remarkably similar until used in a repeater.
    - Use compile if modifying a template. Otherwise, use link.
* Point of a directive is to be the glue between the DOM and the scope.
* Events that occur in non-angular world do not propogate to the angular world.
    - $apply can be used as a gateway/bridge between the two.
* Read out of scope using $watch.
* Write to scope using [$parse](https://docs.angularjs.org/api/ng/service/$parse).
* Observations:
    - Application only has JS imports for categories/types (eg. directives, controllers, filters). Is it because the application is simple, or is this the actual way of importing things?
    - 'use strict' is the first line of the JS files. What is this for?