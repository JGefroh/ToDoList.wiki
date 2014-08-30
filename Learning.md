[Writing Directives](https://www.youtube.com/watch?v=WqmeI5fZcho&list=TLbqzcAlPrQrOUW9aKuBq8NHsNIK2xz1-6)
* If you're writing more than one [https://docs.angularjs.org/api/auto/service/$injector]($injector) per application, you're doing it wrong.
* [$compile](https://docs.angularjs.org/api/ng/service/$compile) service traverses DOM, looks for all directives, and calls their compile function.
* link function creates all the bindings.
* [Content flash](http://en.wikipedia.org/wiki/Flash_of_unstyled_content) can be avoided by using [ngCloak](https://docs.angularjs.org/api/ng/directive/ngCloak).