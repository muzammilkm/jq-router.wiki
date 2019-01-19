## Step 1: Define Routes
```javascript
(function () {
   var routes = {},
	defaultRoute = 'home';

    routes['home'] = {
	url: '#/',
	templateUrl: 'templates/home.html'
    };

    routes['contact'] = {
	url: '#/contact',
	templateUrl: 'templates/contact.html'
    };
}());
```
## Step 2: Set routes and default route
```javascript
    $.router
	.setData(routes)
	.setDefault(defaultRoute);
```

## Step 3: Activate the router, by specifying target to render the template and redirect to default route. 
```javascript
    $.when($.ready)
	.then(function() {
	    $.router.run('.my-view','home');
	});
```