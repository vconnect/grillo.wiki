#JavaScript Documentation

###Component
The behaviour of elements in grillo are controlled by components. A component is a script that defines the behaviour of a part of any project built using grillo. It is added using the component system.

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
A utility in grillo refers to all components that have functions that can be utilised by other components in the project.