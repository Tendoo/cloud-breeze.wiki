The option API can be used in two ways, wether it's for the system or for the user. Tendoo ships a frontend API and a Backend API to interact with theses types of Options.

# Option Frontend API
This section will treat the option management for the frontend api, for the users and the system.

## For the System
sometime, you might want to update a setting of the system without having to refresh entirely a page. It can be made throught an asynchronous request (XHR). Tendoo CMS declare a JavaScript object on each page loaded on the backend called `tendooApi`. This object host various Frontend object (API) which can be use to interact with the system on the system UI. In order to manipulate the option here is out it's made : 

### Creating / updating options
```js
tendooApi.options.save( 'foo', 'bar' ).then( result => {
// result.data consist of a success Object send back by the server.
})
```

### Retreive Options
```js
tendooApi.options.get( 'foo' ).then( result => {
// result.data will return an object with the following shape { value : 'yourvalue' }
})
```

### Delete options
```js
tendooApi.options.delete( 'foo' ).then( result => {
// result.data consist of a success Object send by the server.
})
```