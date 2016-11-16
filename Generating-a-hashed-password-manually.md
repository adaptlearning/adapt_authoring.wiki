Download [this script](https://gist.github.com/dennis-learningpool/4a4a9c01017bc9640478) (and ensure it's named `passwordgen.js`), and put it into the root folder of your `adapt_authoring` install (i.e. the one with the `package.json`).

You can then generate a hash with the following command (where `NEW_PASSWORD` is whatever you want your new password to be):
```
node passwordgen.js NEW_PASSWORD
```