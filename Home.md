## Плагины
`v3.0.0`  
[gulp-haml](https://www.npmjs.com/package/gulp-haml) — для компиляции HAML  

`v2.0.0`  
[gulp-autoprefixer](https://www.npmjs.com/package/gulp-autoprefixer) — автоматически добавляет вендорные префиксы к CSS свойствам  
[gulp-minify-css](https://www.npmjs.com/package/gulp-minify-css) — нужен для сжатия CSS кода  
[gulp-imagemin](https://www.npmjs.com/package/gulp-imagemin) — для сжатия картинок  
[imagemin-pngquant](https://www.npmjs.com/package/imagemin-pngquant) — дополнения к предыдущему плагину, для работы с PNG

`v1.0.0`  
[browser-sync](https://www.npmjs.com/package/browser-sync) — с помощью этого плагина мы можем легко развернуть локальный dev сервер с блэкджеком и livereload, а так же с его помощью мы сможем сделать тунель на наш localhost, что бы легко демонстрировать верстку заказчику  
[gulp-uglify](https://www.npmjs.com/package/gulp-uglify) — будет сжимать JS  
[gulp-sass](https://www.npmjs.com/package/gulp-sass) — для компиляции SCSS  
[gulp-sourcemaps](https://www.npmjs.com/package/gulp-sourcemaps) — отладка кода  
[gulp-rigger](https://www.npmjs.com/package/gulp-rigger) — позволяет импортировать один файл в другой  
[gulp-watch](https://www.npmjs.com/package/gulp-watch) — Будет нужен для наблюдения за изменениями файлов  
[rimraf](https://www.npmjs.com/package/rimraf) — rm -rf для ноды

## Сборщики
`respond` - сборка для одного проекта  
`desmob` - сборка для двух проектов (desktop/mobile)  
`landing` - то же самое что и *respond* - с тем лишь отличием что весь `js` - собирается в один файл

## Инклуды
`html` - //= папка/файл.html  
`js` - //= папка/файл.js  
`sass` - @import 'папка/файл'  
`css` - @import 'папка/файл.css'