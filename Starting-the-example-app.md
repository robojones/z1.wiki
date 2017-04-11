In this guide we will use the built-in example app of z1 to go through the most important commands of z1.

To avoid unnecessary delays we will set the `NODE_ENV` environment variable to `development`. (More information: [development](development))

```
export NODE_ENV=development
```

1. In the first step we will go to the directory where z1 is installed on your system. We can do so by running the following command.

```
cd $(npm root -g)/z1
```

The `npm root -g` command outputs the installation directory for global modules.

2. Now we will try out the [start command](start-command).

The example app of z1 is located in the `example` directory of the z1 module. The command below will try to start that app.

```
z1 start example/
```

As you can see from the output of the command, an app called `exampleApp` is now running.

3. The next step is to try out the [list command](list-command).
  We will need this commands to verify whether our commands have worked or not.

```
z1 list
```

The command above will output a list that contains one line: an app called `exampleApp`. We can now be sure that the start command worked out.

4. We will now try to restart the `exampleApp`. For this purpose we will use the [restart command](restart-command).

```
z1 restart exampleApp
```

After the restart-progress is done, we can again use `z1 list` to see, if the exampleApp is still properly running.

5. Since we do not need the exampleApp any more we will now stop it.

```
z1 stop exampleApp
```

The [stop command](stop-command) should kill all workers of the exampleApp. If we type `z1 list` now, it should not display any app.

This might be interesting:
- [All commands](commands)
- [Starting an existing project](starting-an-existing-project)
