# Just Fill Out These Forms
The most common way to submit data from a web application to the backend is through a form. The `Form` template not only produces a bare-bones form structure, but will serialize and submit forms as well. It also has a built-in `Feedback` option to provide users with form submission results, and some default setup features for [Form Validation](http://formvalidation.io/). These setup defaults can also be extended with other validators.

### Example
```js
var form = new Form({
	validator : Form.validators.formValidation,
	template : $('#orderForm'),
	// by setting useTemplate to true, Form will control 
	// this form element instead of cloning it for re-use
	useTemplate : true,
	feedback : true
});
```

As with all `Template`s, `Form` can be pre-populated with incoming server data, necessary for showing users what is currently set.

```js
var serverData = {
   name : "Order 1",
   id : 1,
   date : "Aug 8, 2016",
   quantity : 44
};
// all form inputs with will be populated by
// associating the input [name] attributes with serverData
form.populate(serverData);
```