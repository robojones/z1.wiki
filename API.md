z1 provides an API for Node.js.

## Require

If you want to use the API, the first step is to require it.

```javascript
const z1 = require('z1')
```

## Methods

### z1.start(dir, args, opt, env)

- __dir__ _&lt;String&gt;_ - Directory of the app you want to start
- __args__ _&lt;Array&gt;_ - Arguments to pass to the app
- __opt__ _&lt;Object&gt;_ - Options that overwrite the ones from the package.json
- __env__ _&lt;Object&gt;_ - Environment variables to set in the app

See: [start command](start-command)

### z1.restart(app, opt)

- __app__ _&lt;String&gt;_ - Name of the app you want to restart
- __opt__ _&lt;Object&gt;_ - Same options as in the restart command

See: [restart command](restart-command)

### z1.restartAll(opt)

See [restart-all command](restart-all-command)

### z1.stop(app, opt)

- __app__ _&lt;String&gt;_ - Name of the app you want to stop
- __opt__ _&lt;Object&gt;_ - Same options as in the stop command

See: [stop command](stop-command)

### z1.list()

__Returns__ an _&lt;Promise&gt;_ that resolves to an object.

The object contains two properties:

- __isResurrectable__ _&lt;Boolean&gt;_ - If this is true you can use [z1.resurrect](#z1resurrect)
- __stats__ _&lt;Object&gt;_ - An object containing information about all running apps.

#### Example

```javascript
const z1 = require('z1')
z1.list().then(data => {
  if(data.isResurrectable) {
    console.log('you can use resurrect')
  }

  // get all appNames
  const appNames = Object.keys(data.stats)
  // log all apps
  console.log(appNames.join())
})
```

See: [list command](list-command)

### z1.info(app)

- __app__ _&lt;String&gt;_ - Name of the app you want to stop

See: [info command](info-command)

### z1.exit()

See: [exit command](exit-command)

### z1.resurrect()

See: [resurrect command](resurrect-command)
