# Performance with GULP

## Minifying CSS

```jsx
function cssReset() {
  return gulp
    .src('./server/dev/reset/reset.css')
    .pipe(cleanCSS())
    .pipe(gulp.dest('./server/static/dist/'));
}
function css() {
  return gulp
    .src(cssFiles)
    .pipe(concat('index.css'))
    .pipe(cleanCSS({ compatibility: 'ie8' }))
    .pipe(autoprefixer({ cascade: false }))
    .pipe(gulp.dest('./server/static/dist/'));
}
```

## Minifying ES

```jsx
function es() {
  return gulp
    .src(jsFiles)
    .pipe(terser())
    .pipe(concat('all.js'))
    .pipe(gulp.dest('./server/static/dist/'));
}
```

## Minifying IMG

```jsx
function img() {
  return gulp
    .src('./server/dev/img/*')
    .pipe(imagemin())
    .pipe(gulp.dest('./server/static/dist/img/'));
}
```

## Build

```jsx
const build = gulp.series(cssReset, css, es, img);
```

## Watcher

```jsx
function watch() {
  gulp.watch(cssFiles, css);
  gulp.watch(jsFiles, es);
}
```
