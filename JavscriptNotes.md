To generate code that is tailored for running in the browser
issue the following command:

```{shell}
$ idris --codegen javascript hello.idr -o hello.js
```

Generating code for NodeJS is slightly different. I DRIS outputs a JavaScript file that can be directly executed
via node.

```{shell}
$ idris --codegen node hello.idr -o hello
$ ./hello
Hello world
```

