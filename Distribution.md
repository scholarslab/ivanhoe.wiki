There is an ANT build file in that automates building the theme. You can view all of the tasks available by typing the following in the project's directory:

```shell
$ ant -p
```

## Packaging

The packaging system uses the `build.properties` to store all of the values used. The only one you really need to change is the `theme.version` which is used in the `styles.css` file and creating the distribution file. After you've updated this value, simply run the `package` task:

```shell
$ ant package
```

This will create two directories, `build` and `dist`. When the build is successful, there will be a new zip file in `dist` of `ivanhoe-[version].zip`. 

## Distribution

After the theme has been created, you will need to upload it to **xxx** and then update the link in the `gh-pages` branch of the repository for `ivanhoe.scholarslab.org`.  