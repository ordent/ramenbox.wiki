### Connect your Routes to available Controller method.
Here's the example to routing the url to available method
```javascript
Route.get('users', 'UserController.index').as('users.index')
Route.post('users', 'UserController.store').as('users.store')
Route.get('users/:id', 'UserController.show').as('users.show')
Route.put('users/:id', 'UserController.update').as('users.update')
Route.delete('users/:id', 'UserController.destroy').as('users.destroy')
```
or use `Route.resource`
```javascript
Route.resource('users', 'UserController')
```