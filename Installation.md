Adonis Ramenbox requires [Adonisjs](https://adonisjs.com/) v4 to run.

Install the dependencies

```sh
$ npm i adonis-bumblebee adonis-lucid-filter --save
$ adonis install @adonisjs/validator
$ adonis install @adonisjs/drive
```

add provider to `start/app.js`

```javascript
const providers = [
  ...
  '@adonisjs/validator/providers/ValidatorProvider',
  '@adonisjs/drive/providers/DriveProvider',
  'adonis-bumblebee/providers/BumblebeeProvider',
  'adonis-lucid-filter/providers/LucidFilterProvider',
  ...
]
```
