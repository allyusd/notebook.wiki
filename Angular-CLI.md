##Angular-CLI

https://github.com/angular/angular-cli

##Prerequisites
Node.js 4 or higher(https://nodejs.org)

NPM 3 or higher

##Usage with yarn
```
ng new PROJECT_NAME --skip-npm
cd PROJECT_NAME
yarn install
ng serve
```

Ref:

[Usage](https://github.com/angular/angular-cli#usage)

[Option for ng new to use yarn instead of npm install](https://github.com/angular/angular-cli/issues/2651)

##Deploying the app via GitHub Pages

```
ng github-pages:deploy --message "Optional commit message"
```

##Updating angular-cli with yarn
```
yarn remove angular-cli
yarn cache clean
yarn global add angular-cli
```

If you type ng command have problem in windows, check [this](https://github.com/yarnpkg/yarn/issues/1324)

Ref:

[Updating angular-cli](https://github.com/angular/angular-cli#updating-angular-cli)

[Migrating from npm](https://yarnpkg.com/en/docs/migrating-from-npm)

[Wrong global path in windows ($basedir)](https://github.com/yarnpkg/yarn/issues/1324)