Inline HTML Sprite Task

```js
gulp.task('sprite', function (done) {
	var svgstore = require('gulp-svgstore');
	var svgmin = require('gulp-svgmin');
	var rename = require('gulp-rename');

	return gulp.src(conf.app + '/sprite/**/[^_]*.svg')
		.pipe(rename({prefix: 'shape-'}))
		.pipe(svgmin())
		.on('error', done)
		.pipe(svgstore({
			inlineSvg: true
		}))
		.on('error', done)
		.pipe(svgmin({
			js2svg: {
				pretty: true,
				indent: '\t'
			},
			plugins: [{
				cleanupIDs: false
			}]
		}))
		.on('error', done)
		.pipe(rename('sprite.svg'))
		.pipe(gulp.dest(conf.assets + '/img'));
});
```