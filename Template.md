# Template It

You need to create HTML on-the-fly for your dynamic web application, such as a user in a list of online users. `Template` makes this easy:

Declare a new class called `User` that extends the `Template` class. `Template` is designed as a base class to extend from.

```js
class User extends Template {

    constructor(){
        var defaults = {
            // provide an HTML string or jQuery object
            template : $('#userTemplate'),
            // define the structure with any CSS classes
            struct : {
               $wrapper : '.user',
               $name : '.user-name',
               $status : '.user-status',
               $activate : 'button[name="activate"]'
            }
        }
        super(defaults);
        return this;
    }

    // add some cool methods of your own
    setName(name){ 
       // all struct options are properties of the class
       this.$name.html(name);
       return this;
    }

    setUserOnline(state = true){
       this.$status.toggleClass('online', state);
       return this;
    }
}
```
### Template option
The `template` option can be a `jQuery` object or a string of HTML. From this, `Template` will deconstruct the HTML into individual class properties, as defined in the `struct` option.

### Struct option
The `struct` option defines the HTML elements of the `template` specified by any CSS class. All properties in the `struct` option become actual class properties. In the above example, `$name` will become the element(s) with a `user-name` class in the template:

```js
// after construction
user.$name.html("New User");
// or inside the class
this.$name.html("New User");
```


The only `struct` option that _must_ be defined is the `$wrapper`, which is the container, or highest level HTML element of the template.

All `jQuery` functions are attached to every `Template` class, and are always applied to the `$wrapper` element. However, the `Template` class itself is always returned, allowing chaining like this:

```js
var user = new User()
   .appendTo('body')
   .setName('Jimmy')
   .setUserOnline()
   .fadeIn();
```

# Manage This

What about managing this list of users? A generic object manager exists in the `Util` library, and has been extended as `TemplateManager` in the `Template` library. `TemplateManager` can take a collection of data objects (like a collection of the `serverData ` objects below) in its `build` method. _Not only_ will it build all the users out of that data, but subsequent `build`s _update_ those users without ever destroying the DOM! This is because `TemplateManager` uses  `$.fn.populate` from the base [$Util library](https://github.com/Voliware/WebUtil) to update each of its managed `Template`'s HTML.

Create a `TemplateManager`

```js
var userManager = new TemplateManager({
   template : User,
   $wrapper : $('#userContainer')
});
```

Pass the object of data objects, AKA the master record, to `build`

```js
var serverData = {
    user1 : {
        name : "Bob",
        status : 1
        active : 0
    }
    user2 : {
        name : "James",
        status : 2
        active : 1
    }
}
userManager.build(serverData);
```

Bask in your glorious hard work

```html
<div id="userContainer">
   <div class="user">
      Name : <span class="user-name" data-name="name">Bob</span>
      Status : <span class="user-status" data-name="status">1</span>
      <button name="activate" disabled>Activate</button>
   </div>
   <div class="user">
      Name : <span class="user-name" data-name="name">James</span>
      Status : <span class="user-status" data-name="status">2</span>
      <button name="activate">Activate</button>
   </div>
</div>
```

[Read more](https://github.com/Voliware/WebUtil/wiki/$Util) about how `$.fn.populate` and `$.fn.populateChildren` can populate any HTML element with a `name` or `data-name` attribute.

# Premade Templates
Here are some premade `Template`s for you to use out-of-the-box. 

1. [Table](https://github.com/Voliware/Template/wiki/Table)
2. [RenderTable](https://github.com/Voliware/Template/wiki/RenderTable)
3. [ControlTable](https://github.com/Voliware/Template/wiki/ControlTable)
4. [Form](https://github.com/Voliware/Template/wiki/Form)
5. [Wizard](https://github.com/Voliware/Template/wiki/Wizard)
6. [Feedback](https://github.com/Voliware/Template/wiki/Feedback)
7. [Bootstrap](https://github.com/Voliware/Template/wiki/Bootstrap)