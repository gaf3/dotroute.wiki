# Controller

Collates functionality in an Application mapped to by Routes

- application - The application that created the controller
- name - The name of the controller used for referencing. Used as application.controllers.{controller name}.
- it - The Object context to render templates by. it: 

```
{stuff: "things"} + template: "I like {{=it.stuff}}" => render: "I like things"
```

The name 'it' is a matter of convention.  The doT.js template engine uses that as the context name so for clarity we do the same in the controller.  

When rendering a template, you can send any object you want but seeing "this.application.render(this.it)" is clearer.

