假如web根目录为http://www.mediav.com/test/

* "./js/src/hello.js"会被解析为"http://www.mediav.com/test/js/src/hello.js"
* "/js/src/hello.js"会被解析为"http://www.mediav.com/js/src/hello.js"
* "js/src/helle.js"会被解析为"http://www.mediav.com/js/sea-module/src/hello.js"