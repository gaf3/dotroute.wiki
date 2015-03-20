# Controller

Collates functionality in an Application mapped to by Routes or referenced in other JavaScript events

## Object

- application - The application that created the controller
- name - The name of the controller used for referencing. Used as application.controllers.{controller name}.
- it - The Object context to render templates by. it: 

```
{stuff: "things"} + template: "I like {{=it.stuff}}" => render: "I like things"
```

The name 'it' is a matter of convention.  The doT.js template engine uses that as the context name so for clarity we do the same in the controller.  

When rendering a template, you can send any object you want but seeing "this.application.render(this.it)" is clearer.

## Application.controller(name,base,actions)

Registers a controller in your app
- name - What to reference the controller by in the app.
- base - An existing controller you'd like to base this one off of.  Can be the name of a contoller in the app or a controller object.  Usually just the name.
- actions - Object of data/functions to assign to the controller.  This is where the magic happens.  (Yes, magic is real. You just have to clap your hands and believe.)

## Suggestions

Do name as bumpy camels: Editor, Runner. It'll be easier to reference them in templates this way. 

## Examples

```javascript
MyApp = new DoTRoute.Application();

MyApp.template("View",
  'This is my data: {{=it.data}}' +
  '<button OnClick="MyApp.go(\'edit\',{{=MyApp.current.path.id)}})">Edit</button>'
);

MyApp.controller("Viewer",null,{
  data: function() {
    this.it = {data: someAPI.data(this.application.current.path.id)};
    this.application.render(this.it);
  }
});

MyApp.route("view","/view/{id:^\\d+$}","View","Viewer","data");

MyApp.template("Edit",
  '<input type="text" id="data" value="{{=this.it.data}}"/>' +
  '<button OnClick="MyApp.controllers.Saver.save()">Save</button>'
);

// Create Editor based on Viewer so we can use the data function

MyApp.controller("Editor","Viewer",{
  save: function() {
    someAPI.save(this.application.current.path.id,$("#data").val());
    this.application.go("view",this.application.current.path.id);
  }
});

MyApp.route("edit","/edit/{id:^\\d+$}","Edit","Editor","data");
```

Going to #/view/5, calls Viewer.data() which grabs 5's data (assuming "stuff") and displays:

```html
This is my data: stuff
<button OnClick="MyApp.go('edit',5)">Edit</button>
```

Clicking the Edit button, calls MyApp.go(), which goes to the edit page, calls data (which is on Viewier) displaying:

```html
<input type="text" id="data" value="stuff"/>
<button OnClick="MyApp.controllers.Saver.save()">Save</button>
```

Changing stuff to "people", clicking the Save button, that calls Editor.save(), which takes the current value of data, saves it to 5, and then jumps to the view page, displaying:

```html
This is my data: people
<button OnClick="MyApp.go('edit',5)">Edit</button>
```
