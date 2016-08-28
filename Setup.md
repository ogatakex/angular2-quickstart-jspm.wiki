```
npm init -y
```

```
npm install \
	babel-preset-es2015 --save-dev \
	babel-register --save-dev \
	typings --save-dev \
	jspm@beta --save-dev \
	gulp --save-dev \
	gulp-webserver --save-dev
```

```
node_modules/.bin/jspm init

Configuration file jspm.config.js does not exist, create it? [Yes]:
Init mode (Quick, Standard, Custom) [Quick]:
Local package name (recommended, optional): 
package.json directories.baseURL: src
package.json configFiles folder [src\]:
Use package.json configFiles.jspm:dev? [No]:
SystemJS.config browser baseURL (optional): /
SystemJS.config transpiler (Babel, Traceur, TypeScript, None) [babel]: TypeScript
```

```
node_modules/.bin/jspm install \
	npm:@angular/core \
	npm:@angular/platform-browser-dynamic \
	reflect-metadata
```

Edit `src/jspm.config.js`
```javascript
SystemJS.config({
  ...
  packages: {
    "app": {
      "defaultExtension": "ts"
    }
  }
  ...
});
```

Edit `package.json`
```
{
  ...
  "scripts": {
    "prepublish": "typings install && jspm install",
    "start": "gulp webserver",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  ...
}
```

Create `tsconfig.json`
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

Create `typings.json`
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

Create `.babelrc`
```json
{
  "presets": ["es2015"]
}
```

Create `gulpfile.babel.js`
```es6
import gulp from 'gulp';
import jspm from 'gulp-jspm';
import useref from 'gulp-useref';
import webserver from 'gulp-webserver';

gulp.task('jspm', () => {
	gulp.src('src/app/main.ts')
		.pipe(jspm({
			selfExecutingBundle: true,
			minify: true
		}))
		.pipe(gulp.dest('dist/app'));
});

gulp.task('webserver', () => {
	gulp.src('src')
		.pipe(webserver({
			livereload: {
				enable: true
			},
			open: true
		}));
});

gulp.task('build', ['jspm']);
```

Create `src/app/app.component.ts`
```typescript
import { Component } from '@angular/core';
@Component({
  selector: 'my-app',
  template: '<h1>My First Angular 2 App</h1>'
})
export class AppComponent { }
```

Create `src/app/app.module.ts`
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

Create `src/app/main.ts`
```typescript
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { AppModule } from './app.module';
platformBrowserDynamic().bootstrapModule(AppModule);
```

Create `src/index.html`
```html
<html>
	<head>
		<title>Angular 2 QuickStart By JSPM</title>
		<meta charset="UTF-8">
		<meta name="viewport" content="width=device-width, initial-scale=1">
		<link rel="stylesheet" href="styles.css">
		<!-- 1. Load libraries -->
		<script src="/jspm_packages/system.js"></script>
		<script src="/jspm.config.js"></script>
		<!-- 2. Configure SystemJS -->
		<script>
			SystemJS.import("/app/main");
		</script>
	</head>
	<!-- 3. Display the application -->
	<body>
		<my-app>Loading...</my-app>
	</body>
</html>
```