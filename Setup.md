```
npm init -y
```

```
npm install \
	babel-preset-es2015 \
	babel-register \
	gulp \
	typings \
	jspm@beta \
	git+https://github.com/adamduren/gulp-jspm.git \
	gulp-useref \
	gulp-webserver \
	--save-dev
```

```
node_modules/.bin/jspm init

Configuration file jspm.config.js does not exist, create it? [Yes]:
Init mode (Quick, Standard, Custom) [Quick]:
Local package name (recommended, optional): angular2-quickstart-jspm
package.json directories.baseURL: src
package.json configFiles folder [src\]:
Use package.json configFiles.jspm:dev? [No]:
SystemJS.config browser baseURL (optional): /
SystemJS.config Node local project path [src\src\]:
SystemJS.config local package main [angular2-quickstart-jspm.js]:
SystemJS.config transpiler (Babel, Traceur, TypeScript, None) [babel]: TypeScript
```

```
node_modules/.bin/jspm install \
	npm:@angular/core \
	npm:@angular/platform-browser-dynamic
```

tsconfig.json
```json
{
  "compilerOptions": {
    "target": "es5",
    "module": "commonjs",
    "moduleResolution": "node",
    "sourceMap": true,
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "removeComments": false,
    "noImplicitAny": false
  }
}
```

typings.json
```json
{
  "globalDependencies": {
    "core-js": "registry:dt/core-js#0.0.0+20160602141332",
    "jasmine": "registry:dt/jasmine#2.2.0+20160621224255",
    "node": "registry:dt/node#6.0.0+20160807145350"
  }
}
```

```
node_modules/.bin/typings install
```

src/app/app.component.ts
```typescript
import { Component } from '@angular/core';
@Component({
  selector: 'my-app',
  template: '<h1>My First Angular 2 App</h1>'
})
export class AppComponent { }
```

src/app/app.module.ts
```typescript
import { NgModule }      from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

import { AppComponent }  from './app.component';

@NgModule({
  imports:      [ BrowserModule ],
  declarations: [ AppComponent ],
  bootstrap:    [ AppComponent ]
})
export class AppModule { }
```

src/app/main.ts
```typescript
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { AppModule } from './app.module';
platformBrowserDynamic().bootstrapModule(AppModule);
```

src/index.html
```html
<html>
  <head>
    <title>Angular 2 QuickStart</title>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" href="styles.css">
    <!-- 1. Load libraries -->
     <!-- Polyfill(s) for older browsers -->
    <script src="node_modules/core-js/client/shim.min.js"></script>
    <script src="node_modules/zone.js/dist/zone.js"></script>
    <script src="node_modules/reflect-metadata/Reflect.js"></script>
    <script src="node_modules/systemjs/dist/system.src.js"></script>
    <!-- 2. Configure SystemJS -->
    <script src="systemjs.config.js"></script>
    <script>
      System.import('app').catch(function(err){ console.error(err); });
    </script>
  </head>
  <!-- 3. Display the application -->
  <body>
    <my-app>Loading...</my-app>
  </body>
</html>
```

.babelrc
```json
{
  "presets": ["es2015"]
}
```

gulpfile.babel.js
```es6
import gulp from 'gulp';
import jspm from 'gulp-jspm';
import useref from 'gulp-useref';
import webserver from 'gulp-webserver';

gulp.task('jspm', () => {
	gulp.src(paths.app + 'main.js')
		.pipe(jspm({
			selfExecutingBundle: true
		}))
		.pipe(gulp.dest(paths.dest + 'static/app'));
});

gulp.task('webserver', () => {
	gulp.src('src')
		.pipe(webserver({
			livereload: {
				enable: true,
				filter: (filename) => {
					return !(filename.match(/.scss$/));
				}
			},
			open: true
		}));
});

gulp.task('build', ['jspm']);
```





