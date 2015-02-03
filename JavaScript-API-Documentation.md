##Basic Concepts

The Grillo framework is based on a component-based structure and uses a couple of terminologies.

###Component
The behaviour of elements (modules or sections) in grillo are controlled by components. A component is a script that defines the behaviour of a part of any project built using grillo. It is added using the component system.

```js
grillo.addComponent('component_name', function(scope){
	var isPrivateThing = true;
	var isAnotherPrivate = true;
	return {
		init:function(){
			// Contains component initialization code
		}
	};
});
```

###Utility
A utility in grillo refers to all components that have functions that can be utilised by other components in the project. They are used for major components that are going to be required within other components for them to function properly. They basically extend the functionality provided by the core system. They are not to be used instead of the pubsub system but can be used in such scenarios where the pubsub system might not be adequate.

##Using the framework
The process of creating javascript components for the VConnect Web has been streamlined by combining them under a single namespace `grillo`.

###Setting up the files
Grillo was designed without dependencies on any external JavaScript library. However, [Modernizr](http://www.modernizr.com) acts as a shim for HTML5 elements that older browsers may not recognize, and provides detection for mobile devices. Modernizr is placed in the `<head>` of the document.

	<script src="/js/vendor/modernizr.js"></script>

Before the closing tag, load the Grillo scripts starting with the `grillo.core.js` file which is required for initialization.

	<script src="/js/grillo.core.js"></script>
	<script src="/js/grillo.alert.js"></script>
	<script src="/js/grillo.modal.js"></script>

Preferably, you should compile all the JS files and any other plugins into a single minified file before loading it on the page. The compilation process would be handled by the grunt build plugin already setup in the project (More on this later).

###Initialization
After all the necessary scripts have been loaded into the page, the app can be initialized by simply calling:

	<script>
  	grillo.init();
	</script>

*This script should be placed at the end of the document.*

###Configuration
You can also provide configuration options which will be used in the initialisation of the various components. For example,

```
#!javascript
grillo.init({
	termsURL: '../test.json',
	locationsURL: '../test.json',
	productlist:{
		majorClass: 'major'
	}
});
```


###Adding Custom Components
You can add other required components to the app easily by structuring your component JS file thus:

```
#!javascript

;(function(window, document, undefined){
	grillo.addComponent('new_comp', function(scope){
		//private variables are placed here...
		
		return {
			init: function(){
				// initialize component...
			}
		};
	});
}(window, document));


```

Note the `;` at the beginning, just before the plugin declaration. This prevents errors when the script is combined with other scripts that are not closed properly. `new_comp` is to be replaced with the name of your component. The initialization code for your component is placed in the `init` function which is automatically called when the application is initialized. Other methods can be added as properties of the returned component object to make them public, or declared with the `var` keyword within the function to keep them private. Your new component script should be placed after the initial `grillo.core.js` file in the HTML or during compilation.

	<script src="/js/grillo.core.js"></script>
	<script src="/js/grillo.new_comp.js"></script>


###Functions
There are a couple of utility functions provided in the grillo scope for use in your custom components and in the global scope to make the development of your application easier, faster, and more efficient. The grillo object is automatically passed to the components (the `scope` variable), thus the utility functions can be accessed with the `scope` object within your component. In the global scope, the functions can be accessed with the `grillo` object. The various functions are explained in details below.

####init()
This method initializes all the components that have been added to the framework.

```js
grillo.init(); // => object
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

####addComponent()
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

####addUtility()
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

####getAttr
Creates a namespaced attribute name based on the specified string parameter. The namespace is specified as a global configuration option. The default namespace is `data-vc-`.

**app.getAttr([str],[val])**

* `str` [string] - The string to create the attribute name from.
* `val` [string] - The value of the attribute to be gotten

e.g.

`grillo.getAttr()` - Returns the attribute namespace. i.e. `data-vc`
`grillo.getAttr("option")` - Returns the namespaced attribute name. i.e. `data-vc-option`
`grillo.getAttr("option", "next")` - Returns the namespaced attribute name. i.e. `[data-vc-option='next']`

####require()
Installs a script file that is required by downloading it and executing its content. It checks to make sure the script is correctly installed by checking the value returned from the test function, and then it executes the callback function. If no test function or value is passed, it installs the script and then executes the callback.

**app.require(script, [test], [callback])**

* `script` [string] - Specifies the key used to store the URL of the script in the `config.require.paths` object.
* `test` [function] - Returns `true` if the script is installed successfully.
* `callback` [function] - Executed after successfully installing script.

e.g.

```
#!javascript
grillo.require('js/skrollr', function(){
	return typeof skrollr !== "undefined";
}), function(){
		console.log("Successfully installed skrollr");
		skrollr.init();
});

grillo.require('jquery.js');
grillo.require('js/jquery.js');
grillo.require('../js/jquery.js');
grillo.require('//max-cdn.com/js/ajax/jquery.js');

//Without extensions
grillo.require('jquery');
grillo.require('js/jquery');
grillo.require('../js/jquery');
grillo.require('grillo.alert');

//Multiple in array
grillo.require(['jquery','js/jquery','../js/jquery','grillo.alert']);

// Reference to URL in paths object e.g. paths.foo
grillo.require('foo');

//With callbacks
grillo.require('jquery.js', successCallback);
grillo.require('jquery.js', testFn, successCallback);
grillo.require('jquery.js', testFn, {
	success: successCallback,
	failure: failureCallback,
	always: alwaysCalledBack
});

```

####render()
A simple function to render a template with the passed data. The render function is adopted from the [Nano templating engine by Trix](https://github.com/trix/nano).

***Basic Usage***

Assuming you have following JSON response:
```
#!javascript
data = {
	user: {
		login: "tomek",
		first_name: "Thomas",
		last_name: "Mazur",
		account: {
			status: "active",
			expires_at: "2009-12-31"
		}
	}
}
```

you can make:

```
#!javascript
grillo.render("<p>Hello {user.first_name} {user.last_name}! Your account is <strong>{user.account.status}</strong></p>", data)
```

and you get ready string:

```
#!html
	<p>Hello Thomas Mazur! Your account is <strong>active</strong></p>
```

###PubSub System
The components that make up the application were designed to function in a decoupled manner (that is to remove any form of dependencies on any other component). This function can be accessed from the grillo object passed into each component. As such, direct communication between components of the application is not recommended. For scenarios where components need to send information between themselves, the pubsub system has been developed to take care of such communications.

The pubsub system basically involves the subscription of a component/function to a specific channel/event in order to receive information from another component/function that publishes to that channel/event. Through this system, components don't need to know of the existence of other components. All that a component is aware of is the specific channel to subscribe to. This also ensures that components do not break and give errors when other components are not available.

The functions in the pubsub system are detailed below:

####publish()
Publishes data to a a specified channel, passing data to subscribers to the channel

**grillo.publish(channel, data)**

* `channel` [string] - Specifies the channel to publish to.
* `data` [object] - Specifies the data to be pushed to the subscribers.

####subscribe()
Subscribes to a specified channel to receive data published into it.

**grillo.subscribe(channel, callback)**

* `channel` [string] - Specifies the channel to publish to.
* `callback` [function] - Function called when there is a publication.

####unsubscribe()
Unsubscribes from a specified channel

**grillo.unscubscribe(channel)**

* `channel` [string] - Specifies the channel to publish to.

###Example Usage Scenario
Assuming there is a resource that we want users to download on the site, and we want to display a thank you message on the page while removing the download button instances on the page:

* There are two download buttons on the page: one on the topbar menu and another at the bottom of the page.
* The topbar is a component of its own.
* The components subscribe to the `vc:downloaded` channel.
* When any of the download buttons is clicked, the download action takes place and then it publishes to the `vc:downloaded` channel.
* The subscribed functions are executed, thus displaying the thank you message and hiding the download buttons.

```
#!javascript
// Filename: init.js
$('.download-button').click(function(){
	// Perform the download function
	// ...
	scope.publish('vc:downloaded', {url:'http://www.google.com/download.png'});
});

// ...
---
// ...somewhere else in the code, like in the topbar component
// Filename: topbar.js
scope.subscribe('vc:downloaded', function(e, data){
	$('.download-button').remove();
	$('.message').html('Thank you for downloading! Downloaded from: ' + data.url);
});

```

##Application-specific Events
In order to fully take advantage of the decoupled nature of the application that was introduced with the pubsub system, there are specific conventions that are to be followed in choosing an event channel for the application. 

* Only `-`, `_`, and alphanumeric characters are allowed in the event name.
* All event channels have to begin with the `vc:` prefix followed by a self-descriptive verb that the channel is for.
* For event channels within a component-specific namespace, the component noun follows instead, and the verb follows after a `/`.

For example,

	vc:component-name/action

Various event channels have been created for specific actions in the application.
These application-specific events are used for publishing and subscribing for published information. The various events are:

* **vc:follow** (Event fired when a user follows another user)
* **vc:unfollow** (Event fired when a user unfollows another user)
* **vc:like** (Event fired when a user likes a business)
* **vc:unlike** (Event fired when a user unlikes a business)
* **vc:save** (Event fired when a user saves a business)
* **vc:unsave** (Event fired when a user unsaves a business)
* **vc:review** (Event fired when a user reviews a business)
* **vc:notify** (Event fired when a notification is to be displayed)

* **vc:lead/submit** (Event fired when lead box is submitted)

##Application-specific Data Attributes
Data attributes are generally used by JS files and plugins as variables to store information that can be extracted by javascript and used in carrying out its functions. Because of its popularity in the community, they are used by various javascript plugins which can cause conflicts when various plugins refer to the same data- attribute. In order to prevent this from happening, the data attributes used within this framework have been namespaced by starting each data attribute with `data-vc`. This namespace can be changed in the config options upon initialization by passing in the new value to `dataNamespace`. Accessing data attributes within the specified namespace can be done using the `attr_name(str)` function which basically generates the data attribute. For example, `attr_name('key')` would return `data-vc-key`.

Some of the predefined data attributes used in the framework are:

* `data-vc-uid` (Contains the user id of the current user in the context)
* `data-vc-eid` (Contains the element id of the other UI element affected in the context)
* `data-vc-role` (Contains the role or purpose of the UI element)
* `data-vc-value` (Contains the value of the role)

##Application-specific Roles
In the process of development, elements on the website are usually bound to javascript to add interactivity to the site.
The method used in specifying the element in JavaScript ranges from using the class, id, a computed selector based on other elements or based on attributes of that element. The problem with the normal way elements are specified is that the selectors are used by the designer in the CSS as well. This becomes an issue if the designer decides to change the name of a class, ID, or the arrangement of the elements on the page, the javascript becomes broken and no longer functions properly.

An easy solution to this is to use a data- attribute specifically assigned for javascript selection of the element. This data attribute in this framework is `data-vc-role`. Assigning a specific role to an element is as simple is adding the specified role in the `data-vc-role` attribute. For example, an element that is used to move to the next item in a list in the current view can be referred to in the javascript by `data-vc-role="next"`.

This method cannot be used for all element selections for obvious reasons, it can only be used for general purpose roles. Some of these roles are listed below:

* follow (element performs the follow-related actions)
* like (element performs the like-related actions)
* save (element performs the save-related actions)
* review (element performs the review action)
* post (element performs the post action)
* next (element performs the next action)
* prev (element performs the previous action)
* show (element performs the show action)
* loading (element shows the loading state)


###grillo API Examples:

	grillo.addUtility('utility');
	grillo.addComponent('component', fn);
	grillo.require('js/jquery.js');
	grillo.publish('event', data);
	grillo.publish('vc:action', parameters);
	grillo.subscribe('event', callback(data));
	grillo.subscribe('vc:action', function(e, result){
		alert('Hey!');
		console.dir(e);
		console.log(result);
	 });
	grillo.notifyMe('notification');
	
	grillo.addComponent('component', ['dependency1', 'dependency2'], fn);
	grillo.getAttr('role'); => 'data-vc-role' //not preferred
	grillo.getAttr('role', 'prev'); => 'prev' //not preferred
	grillo.getEls('role'); => $('[data-vc-role]') //not preferred
	grillo.getEls('role', 'prev'); => $('[data-vc-role="prev"]') //not preferred
	grillo.data('role'); //preferred
	grillo.dataEl('role'); //preferred
	


##JS Compilation and Minification

---

...more coming soon...
