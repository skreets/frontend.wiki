## Плагины
[gulp-autoprefixer](https://www.npmjs.com/package/gulp-autoprefixer) — автоматически добавляет вендорные префиксы к CSS свойствам  
[gulp-minify-css](https://www.npmjs.com/package/gulp-minify-css) — нужен для сжатия CSS кода  
[browser-sync](https://www.npmjs.com/package/browser-sync) — с помощью этого плагина мы можем легко развернуть локальный dev сервер с блэкджеком и livereload, а так же с его помощью мы сможем сделать тунель на наш localhost, что бы легко демонстрировать верстку заказчику  
[gulp-imagemin](https://www.npmjs.com/package/gulp-imagemin) — для сжатия картинок  
[imagemin-pngquant](https://www.npmjs.com/package/imagemin-pngquant) — дополнения к предыдущему плагину, для работы с PNG  
[gulp-uglify](https://www.npmjs.com/package/gulp-uglify) — будет сжимать JS  
[gulp-sass](https://www.npmjs.com/package/gulp-sass) — для компиляции SCSS  
[gulp-sourcemaps](https://www.npmjs.com/package/gulp-sourcemaps) — отладка кода  
[gulp-rigger](https://www.npmjs.com/package/gulp-rigger) — позволяет импортировать один файл в другой  
[gulp-watch](https://www.npmjs.com/package/gulp-watch) — Будет нужен для наблюдения за изменениями файлов  
[rimraf](https://www.npmjs.com/package/rimraf) — rm -rf для ноды

## Структура проекта
```sh
┌ dev  
│  
├─ fonts 
├── futura 
│   
├─ html  `отдельные блоки html кода вставляемые при помощи конструкции //= html/layout/header.html`  
├── layout  
├─── header.html  
├─── footer.html  
│  
├─ js  
├── script.js  `файл для сборки всех js-ов, использует конструкцию //=`  
│  
├─ sass  
├── mixin  
├─── css3.sass
├─── fonts.sass  
├─── gradient.scss 
│   
├── page  
├─── layout.sass  
├─── main.sass  
├─── reset.sass  
│  
├── variables  
├─── color.scss  
│  
├── styles.scss  `сборщик всех стилей, на выходе style.css`
│  
│  
├ prod  
├─ static  
├─ index.html
```

## Инклуды
`html` - //= папка/файл.html  
`js` - //= папка/файл.js  
`sass/css` - @import 'папка/файл' (для scss), @import 'папка/файл.css' (для css)