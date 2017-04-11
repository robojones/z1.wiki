The info command provides you detailed information about a specific Node.js app that you started with z1.

### Usage

```
z1 info [appName]
```

- __appName__ _(optional)_ - name of your app

__Tip:__
If you do not know the appName you can simply `cd` to the directory and use the command without an `appName`.
You can also use the [list command](list-command) to find out what apps are running.

### Example

```
user@server ~ $ z1 info homepage
```

or

```
user@server ~/websites/homepage $ z1 info
```