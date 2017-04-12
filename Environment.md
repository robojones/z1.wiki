z1 automatically sets some environment variables which you can use in your Node.js apps.

- __PORTS__ - The ports that you app should listen to, separated by commas.
- __PORT__ - The first element of __PORTS__
- __APPNAME__ - The name of you Node.js app

## Example

Usage with express:
```javascript
const app = require('express')()

//...add some routes...

app.listen(+process.env.PORT)
```