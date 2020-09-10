### Initializing Controller via Extend
Import `RamenController` :
```javascript

const {
    RamenController,
} = require("@ordentco/ramenbox/src/Controller/RamenController");

```

This controller will give you all 5 basic CRUD method [GET, POST, PUT, DELETE]

extends controller with `RamenController`
```javascript

class UserController extends RamenController {
    ...
}

```

add service to constructor
```javascript

const UserService = use('App/Services/UserService')

class UserController extends RamenController {
    constructor() {
        super(new UserService());
    }
}

```

Full Example `app/Controllers/Http/UserController.js`
```javascript

const {
    RamenController,
} = require("@ordentco/ramenbox/src/Controller/RamenController");

const UserService = use('App/Services/User')

class UserController extends UserController {
    constructor() {
        super(new UserService());
    }
}

module.exports = UserController

```