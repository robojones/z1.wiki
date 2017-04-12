The start command allows you to start a Node.js application.

### Usage

```
z1 start [options] [dir] [-- [arguments]]
```

- __dir__ _(optional)_ - Directory where your app is located
- __arguments__ _(optional)_ - Arguments to pass to your app

### Options

The options will overwrite the values specified in the package.json of your project.

```
-h, --help               output usage information
-n, --name <name>        name of your app
-p, --ports <ports>      ports that your app listens to
-w, --workers <workers>  count of workers (default: number of CPUs)
-o, --output <output>    directory for the log files of this app
-e, --env <env>          environment variables e.g. NODE_ENV=development
```

### Example

#### Basic usage

Load all the properties from the package.json file in the directory.

```
user@server ~/websites/homepage $ z1 start
```

or with dir argument:

```
user@server ~ $ z1 start websites/homepage
```

#### Custom usage

Use options to change the name, ports, amount of workers,...

```
user@server ~/websites/homepage $ z1 start --name home --ports 80,5000 --workers 3
```