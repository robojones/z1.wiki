The stop command allows you to stop Node.js applications that have been [started](start-command) with z1.

### Usage

```
stop [options] [appName]
```

- __appName__ - name of your app

__Tip:__
If you do not know the appName you can simply `cd` to the directory and use the command without an `appName`.
You can also use the [list command](list-command) to find out what apps are running.

### Options

```
-h, --help               output usage information
-t, --timeout <timeout>  time until the workers get killed
-s, --signal <signal>    kill signal
```

### Example

```
user@server ~ $ z1 stop homepage
```

or

```
user@server ~/websites/homepage $ z1 stop
```