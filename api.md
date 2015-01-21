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
	grillo.getAttr('role'); => 'data-vc-role'
	