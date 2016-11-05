# More Than a Table
Tables on their own can be useful, but they provide even more functionality as a `ControlTable`, which extends `RenderTable`. When you need to **delete, edit, view** or manipulate a table row in some way, `ControlTable` provides an excellent base to add buttons to the end of each row.

### Example
_This wiki does not allow buttons, so they are replaced with links_
<table class="table">
<thead>
    <tr>
        <th>Player</th>
        <th>Goals</th>
        <th>Assists</th>
        <th></th>
        <th></th>
        <th></th>
    </tr>
</thead>
<tbody>
<tr>
        <td>Wayne Gretzky</td>
        <td>894</td>
        <td>1,963</td>
        <td><a href="#">View</a></td>
        <td><a href="#">Update</a></td>
        <td><a href="#">Delete</a></td>
    </tr>
<tr>
        <td>Brent Gretzky</td>
        <td>1</td>
        <td>3</td>
        <td><a href="#">View</a></td>
        <td><a href="#">Update</a></td>
        <td><a href="#">Delete</a></td>
    </tr>
</tbody>
</table>

### Delete Button
This button simply deletes the row from the table HTML. If it needs to do more for your application, such as actually delete a row in a database, you must extend `ControlTable` and override the `_createDeleteButton` method:

```js
class PlayerStatsTable extends ControlTable {

    constructor(){
       super();
    }

    _createDeleteButton(data){
         // optionally maintain the original functionality
         var $btn = super._createDeleteButton(data);
         // add something to the click event
         $btn.click(function(){
             Server.deleteDatabaseRow(data);
         });
         return $btn;
    }
}
```

### View Button
The `view` and `update` buttons unfortunately do nothing out-of-the-box, as `ControlTable` (nor its creator!) have any idea what your application should do when these buttons are clicked. Just like the `delete` button, it may be necessary to override these methods in your own `ControlTable` class.

```js
_createViewButton(data){
     // at least the button is created 
     var $btn = super._createViewButton(data);
     $btn.click(function(){
         Server.getRowData(data)
             .done(function(serverData){
                  showViewModal(serverData);
             });
     });
}
```
### Update Button
```js
_createUpdateButton(data){
     // at least the button is created 
     var $btn = super._createUpdateButton(data);
     $btn.click(function(){
         Server.getRowData(data)
             .done(function(serverData){
                  showUpdateModal(serverData);
             });
     });
}
```