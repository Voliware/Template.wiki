# Table was Template's First Crush
The most basic class that extends the `Template` class is probably the one that proves its worth. Any time you need to show tabular data, you just need two things: an HTML `<table>`, and some data... and a function that turns that data into table `<tr>`s.. and a function that updates those rows and `<td>`s... and a function that wipes or rebuilds the table... and.. you see where this is going.

Just do this:

```js
var data = [
   ['Web Man', 4, 26, 26],
   ['Test Man', 2, 10, 10]
];
var myTable = new Table({
   rowHeaders : ['Developer', 'Hours Worked', 'Hours Saved', 'Hours to Party']
})
  .appendTo('body')
  .build(data);
```
<table class="table">
<thead>
    <tr>
        <th>Developer</th>
        <th>Hours Worked</th>
        <th>Hours Saved</th>
        <th>Hours to Party</th>
    </tr>
</thead>
<tbody>
<tr>
        <td>Web Man</td>
        <td>4</td>
        <td>26</td>
        <td>26</td>
    </tr><tr>
        <td>Test Man</td>
        <td>2</td>
        <td>10</td>
        <td>10</td>
    </tr></tbody>
</table>

Too easy, right? Although we only made a basic table out of data that happened to be ordered the way we want (an object or an array containing arrays of data). What if the data comes out of order, in an object? All you need is to provide a template in the form of `jQuery` or a string and include `name` or `data-name` attributes in the HTML.

Let's imagine you wrote the table template in your actual HTML file. You can now easily template it and use it to create tables.

```html
<table class="table" id="hoursTableTemplate">
    <thead>
        <tr>
            <th>Developer</th>
            <th>Hours Worked</th>
            <th>Hours Saved</th>
            <th>Hours to Party</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><span data-name="man"></span></td>
            <td><span data-name="worked"></span></td>
            <td><span data-name="saved"></span></td>
            <td><span data-name="party"></span></td>
        </tr>
    </tbody>
</table>
```
`Table` will take your HTML template, seek out the pieces it needs, and template your table so it can then build it. Note the `data-name` attributes. `Table`'s `build` method populates rows by using Util`'s `$.fn.populate()`, which will only populate HTML elements with `name` or `data-name` attributes.

```js
var data = {
   0 : {
      man : 'Web Man',
      worked : 4,
      saved : 26,
      party : 26
   },
   1 : {
      man : 'Test Man',
      worked : 2,
      saved : 10,
      party : 10
   }
};
```
```js
var myTable = new Table({
    template : $('#hoursTableTemplate')
})
  .appendTo('body')
  .build(data);
```
As expected, the result is the same...

<table class="table">
<thead>
    <tr>
        <th>Developer</th>
        <th>Hours Worked</th>
        <th>Hours Saved</th>
        <th>Hours to Party</th>
    </tr>
</thead>
<tbody>
<tr>
        <td>Web Man</td>
        <td>4</td>
        <td>26</td>
        <td>26</td>
    </tr><tr>
        <td>Test Man</td>
        <td>2</td>
        <td>10</td>
        <td>10</td>
    </tr></tbody>
</table>

# Made from 100% Post-Processed Data

If you mean to massage your raw data before it gets built into a table, `Table` has a method called `processRow` that can be overwritten, by `extend`ing `Table` as a child class. For example, if you had a table with rows, and those rows could be deleted, you might write something like this:
```js
_processRow(data){
	var self = this;
	data.developer = "Developer " + data.developer;
	data.party = data.party > 10 ? '<strong>'+data.party+'</strong>' : data.party;
	data.deleteRow = $('<button type="button" class="delete"></button>')
		.click(function(){
			self.deleteRow(data._id);
		});
	return data;
}
```
`deleteRow` would populate an element with a `data-name="deleteRow"` attribute in a  `<td>` in your table's template.


How about more? Take a look at `Table`'s beautiful child, [RenderTable](../wiki/RenderTable) - a table that can rebuild itself without wiping the DOM, meaning no page popping or jumping.