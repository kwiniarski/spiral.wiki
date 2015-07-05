Your application in Spiral is build from **resources**. In the most simple form resource is an object witch you can create, fetch, update or destroy. Those four default actions are represented by HTTP verbs: POST, GET, PUT, DELETE which are mapped to your [model's](./Models.md) primary methods: `create`, `find`, `update` and `destroy`.

## How resource is created

To create resource you need model or controller. You can also have both, then resource is mix of actions found in model and controller, where controller actions take precedence.

### Model

When we have only model then four primary actions are created by Spiral automatically using blueprints. Lets say we have following model:

```js
// @file api/models/users.js
module.exports = function (sequelize, Sequelize) {
	return sequelize.define('Users', {
		name: Sequelize.STRING
	});
});
```

Using blueprints this model will be mounted as a resource under following routes:

* `GET /users/:id?`
* `POST /users`
* `PUT /users/:id`
* `DELETE /users/:id`

### Controller

When we have only controller then all methods defined in it will be mounted as a route in resource. How route (URL) is created depends on:

* method name
* routes configuration file (`config/controllers.js`)

#### Method name

Consider following controller file:

```js
// @file api/controllers/users.js
var spiral = require('spiral');
module.exports = {
	friends: function (req, res, next) {
		return spiral.models.users.findAll({
			where: { ... }
		});
	}
};
```

This will create `GET /users/friends` route.

However you may want to put your method under different route or different HTTP verb. This is were configuration file is needed.

#### Routes configuration

Routes configuration is kept in `config/controllers.js` file. Example:

```js
module.exports = {
	users: {
		friends: {
			methods: ['GET', 'POST'],
      		mountPath: /^\/list-friends\/(\d+,?)*$/i
		},
	}
};
```
 
This is configuration for method from earlier code snippet. It will make your method available on two routes:

* `GET /users/list-friends/:ids?`
* `POST /users/list-friends/:ids?`

With this example you are responsible to prepare your method in the way, it will support both GET and POST and nothing more. Additionally it should validate any arguments passed from the URL.