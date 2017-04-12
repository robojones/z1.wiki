The logs command outputs the stdout and stderr of a Node.js app that you started with z1.

### Usage

```
z1 logs [options] [appName]
```

- __appName__ _(optional)_ - name of your app

__Tip:__
If you do not know the appName you can simply `cd` to the directory and use the command without an `appName`.
You can also use the [list command](list-command) to find out what apps are running.

### Example

```
user@server ~ $ z1 logs homepage
```

or

```
user@server ~/websites/homepage $ z1 logs
```