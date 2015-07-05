# Debugging and logging

Spiral framework uses two different libraries to make error reporting and debugging. First one is [winston](https://github.com/winstonjs/winston) which is used for error reporting. Second one is [debug](https://github.com/visionmedia/debug) which is used for debugging.

## Application phases

Reporting and debugging is separated to "boot" and "run time" phases. During "boot" phase (from the moment application is started to the moment when application is ready and starts to listen) you can use debug library. When application is ready and running ("run time" phase) winston is used.

### Boot

During boot any error will terminate application and output error to console.

### Run time 

During run time errors inside Spiral are caught and reported to equivalent log. 

## Debugging

For more information how to use debug, look into its [documentation](https://github.com/visionmedia/debug).

Basic usage:

```bash
DEBUG=spiral:* node your/app
```

This will output something like this:

```
spiral:model register: roles (roles) +1ms
spiral:model register: users (users) +1ms
spiral:model associate: roles +3ms
spiral:model associate: users +1ms
spiral:controller "users.find": {"mountPath":{}} +2ms
spiral:controller "users.addAvatarImage": {"methods":["POST"],"mountPath":"/add-image"} +0ms
spiral:policy roles.*: ["isTrusted"] +1ms
spiral:policy roles.create: ["isTrusted"] +0ms
spiral:policy roles.update: ["isTrusted"] +0ms
spiral:policy roles.find: ["isTrusted"] +0ms
spiral:policy roles.destroy: ["isTrusted"] +0ms
spiral:action   POST /roles/<string>: create() +1ms
spiral:action    GET /roles/<string>: find() +0ms
spiral:action    PUT /roles/:id([a-z0-9]+)<string>: update() +0ms
spiral:action    GET /roles/:id([a-z0-9]+)<string>: find() +0ms
spiral:action DELETE /roles/:id([a-z0-9]+)<string>: destroy() +1ms
spiral:policy users.*: ["isAuthenticated","asAdmin"] +0ms
spiral:policy users.create: ["isAuthenticated","asAdmin"] +0ms
spiral:policy users.update: ["isAuthenticated","asAdmin"] +1ms
spiral:policy users.find: ["isAuthenticated","asAdmin"] +0ms
spiral:policy users.destroy: ["isAuthenticated","asAdmin"] +0ms
spiral:policy users.addAvatarImage: ["isAuthenticated","asAdmin"] +1ms
spiral:action   POST /users/<string>: create() +0ms
spiral:action    GET /users/<string>: find() -> RequestError.NotFound() +0ms
spiral:action    PUT /users/:id([a-z0-9]+)<string>: update() +0ms
spiral:action DELETE /users/:id([a-z0-9]+)<string>: destroy() +1ms
spiral:action    GET /users/:id([a-z0-9]+)<string>: find() -> RequestError.NotFound() +0ms
spiral:action    GET /users/^\/([\w\.]+@[\w\.]+)$/i<object>: find() +0ms
spiral:action   POST /users/add-image<string>: addAvatarImage() +0ms
```

This will give you some insight what application is during when booting. In general it will give you information about:

* models which are loaded and associated (`spiral:model`), 
* user defined actions (and their configuration) which are added to the resources through the controllers (`spiral:controller`),
* policies which have been assigned to the specified resource/action (`spiral:policy`),
* actions which have been mounted (`spiral:action`).

Of course you can limit debug output only to selected type of information. For example `DEBUG=spiral:action node your/app` will give you only information about actions being mounted.

Moreover, when you use `DEBUG=* node your/app` then next to Spiral debugging information also debugging from underling modules (like Express) will be displayed.

## Logging

### Access log

This log is internal to Spiral and uses morgan middleware to create output. Application developer has an option to configure log output formatting (morgan format) and storage (winston transport) of this log. This log supports only 3 levels:

* error: only 5xx responses (default)
* warn: only 5xx and 4xx responses
* info: all responses

You mast note, that due to morgan limitations, those are not winston log levels. Winston will always log using info level so setting anything other will disable output recording.

### Error log

This log is exposed to the application developer.