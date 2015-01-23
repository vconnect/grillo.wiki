#Grillo JavaScript API Documentation

##init()
This method initializes all the components that have been added to the framework.

```js
grillo.init();
```

It can also accept a config object to configure the framework for specific use. The config object would also contain objects that define the config options of the various components added to the framework. Within the components, the `config` object can be accessed via `grillo.config`.

```js
grillo.init({
	require:{
		baseUrl: 'js/',
		paths: {
			foo: 'vendor/foo.1.1.js'
		}
	},
	productlist:{
		majorClass: 'major'
	}
});
```

##addComponent()
This method is used to add a component to the framework. The method defines a function that returns an object containing the `init` method as well as other public methods. The grillo scope is passed to the method defining the component, such that all utility functions and public APIs of the framework can be accessed.

```js
grillo.addComponent('dolphin', function(scope){
	// private function definition
	var events = function(){
		// code for the events function
	}
	return{
		init:function(){
			runTest('Dolphin component initialized.');
			console.dir(scope);
			events(); // accessing private function
		}
	}
});
```

##addUtility()
This method is used to add a utility to the framework. This basically adds the returned object/function to the grillo scope so it is accessible by other components within the framework. The grillo scope is passed to the method defining the component, such that all utility functions and public APIs of the framework can be accessed.

```js
grillo.addUtility('dolphinUtil', function(scope){
	return function(text){
		console.log(scope.config);
		console.log('Dolphin utility executed: ' + text);
	}
});

// using the utility function
grillo.dolphinUtil('hello world.');
```

##publish()


##subscribe()

...more coming soon...

grillo.init(); => object

grillo.init({
	require:{
		baseUrl: 'js/',
		paths: {
			foo: 'vendor/foo.1.1.js'
		}
	},
	productlist:{
		majorClass: 'major'
	}
});

grillo API:

	grillo.addUtility('utility');
	grillo.addComponent('component', fn);
	grillo.require('js/jquery.js');
	grillo.publish('event', data);
	grillo.subscribe('event', callback(data));
	grillo.notifyMe('notification');
	
	grillo.addComponent('component', ['dependency1', 'dependency2'], fn);
	grillo.getAttr('role'); => 'data-vc-role' //not preferred
	grillo.getAttr('role', 'prev'); => 'prev' //not preferred
	grillo.getEls('role'); => $('[data-vc-role]') //not preferred
	grillo.getEls('role', 'prev'); => $('[data-vc-role="prev"]') //not preferred
	grillo.data('role'); //preferred
	grillo.dataEl('role'); //preferred
	
	dat-vc-gh
	dst-vc-gh