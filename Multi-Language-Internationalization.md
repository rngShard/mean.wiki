Currently, the boilerplate is being setup via [Angular's Internationalization (i18n)](https://angular.io/guide/i18n) functionality to support an **English** and **German** version of the application.

# Using i18n with Angular

- add `i18n` attributes to html-tags to manage their HTML content or add i18n-[attrName] to manage the value of said attribute
- the `ng i18n` command (also provided in `package.json` file) builds, based on configuration specified in `angular.json`, output files that contain all strings marked with _i18n_ tags, which then can be managed and translated in these (xlf)-files
- building the application then takes into account different xlf-files (one per language) and builds multiple sources in the `dist`-directory
  - the Node-application exposes all next to one another, s.t. uri-route (first path; --> *localhost/[2-digit-lang]*) identifies the language

# Adding a new Language

In order to add a new language - abbreviated with 2 letters, like **xy**, e.g. *cn* for Chinese - to the application, do the following:

- in `package.json:12f`, under _scripts_, add new script
```json
"build:xy": "ng build --output-path=dist/xy/ --baseHref=/xy/ --i18nLocale=xy --i18nFile=src/locale/messages.xy.xlf",
```
- in `package.json:19`, under _scripts_, append `xy` to the `extract-i18n`-script's `xliffmerge`-arguments
```json
"extract-i18n": "ng xi18n --output-path locale && xliffmerge --profile src/xliffmerge.json en de xy"
```
- then: run `npm run-script extract-i18n` and translate the respective xlf file (in `src/locale/`)
- in `server/config/express.js:26`, add `xy` to the array
```javascript
const langs = ['en', 'de', 'xy'];
```
- in `server/config/strings.js`, copy an existing (probably *en*) object of strings and add a new one named `xy`
- in `src/app/home/home.component.html`, add additional link to language page href

# Comments

### 1. Config maintenance in angular.json configs not ideal, thus done directly in package.json scripts

Configuration would ideally be maintained in `angular.json` like

- in `angular.json`, under _projects:[proj-name]:architect:build:configuration_, add new build-config with
```json
"xy": {
  "outputPath": "dist/xy/",
  "baseHref": "/xy/",
  "i18nFile": "src/locale/messages.xy.xlf",
  "i18nFormat": "xlf",
  "i18nLocale": "xy"
}
```
- in `angular.json`, under _projects:[proj-name]:architect:serve:configuration_, add new serve-config with
```json
"xy": {
  "browserTarget": "angular-material:build:xy"
}
```
... but this interferes with --production configs for deployment.

### 2. Server-side translation files cannot be integrated into i18n process

The file `server/config/strings.js` unfortunately needs to be disconnected from i18n strings. Server-side there will however not be much free-text to be exposed anyways.