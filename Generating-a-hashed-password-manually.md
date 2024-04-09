We use [bcrypt](https://en.wikipedia.org/wiki/Bcrypt) to store our users' passwords, so you'll need to make sure you generate a compatible hash if you're looking to change a password value manually. Don't worry if you don't know how to do this, we've written a script to automate the process for you.

Firstly, download a copy of [the script](https://gist.github.com/dennis-learningpool/4a4a9c01017bc9640478) and ensure it's named `passwordgen.js` (or make sure you reference this file in the command below), and put it into the root folder of your `adapt_authoring` install (i.e. the one with the `package.json`).

You can then generate a hash with the following command (where `NEW_PASSWORD` is whatever you want your new password to be):
```
node passwordgen.js NEW_PASSWORD
```

## Alternative method

You can also generate a bcrypt password using a [free online tool like this](https://www.browserling.com/tools/bcrypt).