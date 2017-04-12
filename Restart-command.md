The restart command allows you to restart Node.js apps that have been [started](start-command) with z1.
The restart is seamless. No requests will be rejected.

### Usage

```
z1 restart [options] [appName]
```

- __appName__ _(optional)_ - name of your app

__Tip:__
If you do not know the appName you can simply `cd` to the directory and use the command without an `appName`.
You can also use the [list command](list-command) to find out what apps are running.

### Options

```
-h, --help               output usage information
-t, --timeout <timeout>  time until the old workers get killed
-s, --signal <signal>    kill signal for the old workers
```

By default the timeout is set to `30000` (= 30s).
If the NODE_ENV environment variable is set to `development` the timeout is `0`.

### Example

```
user@server ~ $ z1 restart homepage
```

or

```
user@server ~/websites/homepage $ z1 restart
```