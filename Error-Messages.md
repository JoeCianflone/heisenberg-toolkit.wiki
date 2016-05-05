
##Unable to run this gulp task because your directories are not set up correctly...

```
Unable to run this gulp task because your directories are not set up correctly...
For more information, please see https://github.com/heisenberg-toolkit for more information
```

By default Heisenberg has folder names that need to be replaced in the gulpfile. Those names are `{{dest}}` and `{{src}}`. When you install Heisenberg via the installer, we can correctly replace those dummy names. If you downloaded directly from Github you're going to need to go into the following files and replace the folders:

+ `gulp/config.js`
+ `heisenberg.html`
+ `bower.json`
+ `.heisenberg`
+ `.gitignore`
+ `.bowerrc`

Once you've replaced the `{{dest}}` and `{{src}}` in all those files gulp will now work.
