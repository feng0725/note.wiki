````
// gulpfile.js
var gulp = require('gulp'),
	htmlmini = require('gulp-html-minify'),
	useref = require('gulp-useref'),
	uglify = require('gulp-uglify'),
	csso = require('gulp-csso'),
	filter = require('gulp-filter'),
	RevAll = require('gulp-rev-all'),
	del = require('del');

gulp.task('default',['del'], function () {
	var jsFilter = filter('./WebRoot/page/**/*.js',{restore:true}),
		cssFilter = filter('./WebRoot/page/**/*.css',{restore:true}),
		htmlFilter = filter(['./WebRoot/page/**/*.html'],{restore:true});
	gulp.src('./WebRoot/page/**/*.*')
		.pipe(useref())                         // 解析html中的构建块
		.pipe(jsFilter)                         // 过滤所有js
		.pipe(uglify())                         // 压缩js
		.pipe(jsFilter.restore)
		.pipe(cssFilter)                        // 过滤所有css
		.pipe(csso())                           // 压缩优化css
		.pipe(cssFilter.restore)
		.pipe(RevAll.revision({                 // 生成版本号
			dontRenameFile: ['.html','.jsp','.jpg','.gif','.png'],          // 不给 html 文件添加版本号
			dontUpdateReference: ['.html','jsp','.jpg','.gif','.png']      // 不给文件里链接的html加版本号
		}))
		.pipe(htmlFilter)                       // 过滤所有html
		.pipe(htmlmini())                       // 压缩html
		.pipe(htmlFilter.restore)
		.pipe(gulp.dest('dist'))
})

gulp.task('del',function () {
	del('dist');                               // 构建前先删除dist文件里的旧版本
})
`````

````
  // package.json
  {
  "name": "testgulp",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC",
  "devDependencies": {
    "del": "^3.0.0",
    "gulp": "^3.9.1",
    "gulp-csso": "^3.0.1",
    "gulp-filter": "^5.1.0",
    "gulp-html-minify": "0.0.14",
    "gulp-rev-all": "^0.9.7",
    "gulp-uglify": "^3.0.0",
    "gulp-useref": "^3.1.5"
  }
}

````