#Template It

You need to create HTML on-the-fly for your dynamic web application, such as a user in a list of online users. How do you do it?  Using classes and ES6, `voli-api`'s `Template` class makes this easy:

Declare a new class called `User` that extends the `Template` class. This is a powerful class at the heart of all DOM related classes. `voli-api` wants you to extend classes and override methods.

```js
class User extends Template {
    constructor(){
        var defaults = {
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

Set the template using a `jQuery` object or a string of HTML. Define the HTML `struct` of the `Template`, most importantly the `$wrapper`, the parent container of the HTML element. All `jQuery` functions are attached to the `Template` class as if it were a `jQuery` object, while still returning the class itself. Each `jQuery` function call is actually applied to the `$wrapper` property, however. So, yes, you can do this:

```js
var user = new User()
   .appendTo('body')
   .setName('Jimmy')
   .setUserOnline()
   .fadeIn();
```

How about populating the data? You can write your own methods, as seen above, or use the `voli-api`'s convenient `jQuery` extension, `$.fn.populate` and `$.fn.populateChildren`, found in the [$Util](https://github.com/Voliware/voli-api/wiki/Util) class. 

```js
var userData = {
    name : "Buddy",
    status : 1,
    activate : 0
};
var user = new User();
user.populateChildren(userData);
```

The result, as raw HTML, is:

```html
<div class="user">
   Name : <span class="user-name" data-name="name">Buddy</span>
   Status : <span class="user-status" data-name="status">1</span>
   <button name="activate" disabled>Activate</button>
</div>;
```

The elements have been populated according to the `name` and `data-name` attributes, which were written into the template itself.

#Manage This

What about managing this list of users? A generic object manager exists in the `Util` library, and has been extended as `TemplateManager` in the `Template` library. `TemplateManager` can take an object of data objects (like a collection of the `userData` objects above) in its `build` method. _Not only_ will it build all the users out of that data, but subsequent `build`s _update_ those users without ever destroying the DOM! This is because `TemplateManager` uses  `$.fn.populate` to update each of its managed `Template`'s HTML.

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
    },.....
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

#Premade Templates
The `voli-api` provides some premade `Templates` for you to use out-of-the-box. 

1. [Table](https://github.com/Voliware/voli-api/wiki/Table)
2. [DataTable](https://github.com/Voliware/voli-api/wiki/DataTable)
3. [Form](https://github.com/Voliware/voli-api/wiki/Form)
4. [Wizard](https://github.com/Voliware/voli-api/wiki/Wizard)
5. [Feedback](https://github.com/Voliware/voli-api/wiki/Feedback)

The [Bootstrap library](https://github.com/Voliware/voli-api/wiki/Bootstrap) provides premade `Bootstrap` `Templates` as well