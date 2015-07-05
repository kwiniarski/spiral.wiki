Policies are used to manage access to the API [Resources](./resources.md). You can think of policies as security rules. Each rules can be applied in defined order to specific resource or even specific resource action.

## Configuration file

Policies are configured with `config/policies.js`. This file is a standard Node.js module which exports configuration object in the following structure:

```js
module.exports = {
    resource: {
		'*': false,
		find: true,
        action: ['isAuthorized', 'isAdmin']
	}
}
```
