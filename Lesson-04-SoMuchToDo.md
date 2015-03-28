# Lesson Four - So Much ToDo

In this lesson, we'll actually create a semi useful app, and maybe troll Ember.js a little. 

## Goal

We're going to create Ember.js's ToDo example in doTRoute.js.  Seriously, I ain't trolling.  I just thought it'd be nice to see the same app done two different ways so folks can solidly evaluate which framework works best for them and their business needs. 

## Business Requirements

When starting a project, I find it best to have a solid set of business requirements which you can translate into a functional spec and use as a guide for decisions. But in this case since we're doing a comparison, we can start straight up with the functional spec.  Here it is from the Ember site:

1. It displays a list of todos for a user to see. This list will grow and shrink as the user adds and removes todos.
2. It accepts text in an input for entry of new todos. Hitting the enter key creates the new item and displays it in the list below.
3. It provides a checkbox to toggle between complete and incomplete states for each todo. New todos start as incomplete.
4. It displays the number of incomplete todos and keeps this count updated as new todos are added and existing todos are completed.
5. It provides links for the user to navigate between lists showing all, incomplete, and completed todos.
6. It provides a button to remove all completed todos and informs the user of the number of completed todos. This button will not be visible if there are no completed todos.
7. It provides a button to remove a single specific todo. This button displays as a user hovers over a todo and takes the form of a red X.
8. It provides a checkbox to toggle all existing todos between complete and incomplete states. Further, when all todos are completed this checkbox becomes checked without user interaction.
9. It allows a user to double click to show a textfield for editing a single todo. Hitting the enter key or moving focus outside of this textfield will persist the changed text.
10. It retains a user's todos between application loads by using the browser's localstorage mechanism.

## Codin'

As with the other lessons, if you don't feel the awesome power that is the light of codin' today, I've already set one up.  Give it a gander at [So Much ToDo](http://gaf3.github.io/dotroute/lessons/so-much-todo).

### Setup

Create a directory called so-much-todo with a js subdirectory. 

Then grab [jQuery](http://jquery.com/) and [doT.js](http://olado.github.io/doT/) from the respective places and place them in so-much-todo/js.

Then grab doTRoute.js from the repo [here](https://github.com/gaf3/dotroute/blob/master/src/doTRoute.js), and place it in so-much-todo/js. 

Finally, grab the Ember files [style.css](http://emberjs.com.s3.amazonaws.com/getting-started/style.css) and [bg.png](http://emberjs.com.s3.amazonaws.com/getting-started/bg.png) place them in the so-much-todo. 

Finally create an index.html file in so-much-todo, which is basically stolen from Ember.js's site:

```html
<!doctype html>
<html>
  <head>
    <meta charset="utf-8">
    <title>So Much ToDo!</title>
    <link rel="stylesheet" href="style.css">
  </head>
  <body>
    <section id="todoapp">
      <header id="header">
        <h1>todos</h1>
        <input type="text" id="new-todo" placeholder="What needs to be done?" />
      </header>

      <section id="main">
        <ul id="todo-list">
          <li class="completed">
            <input type="checkbox" class="toggle">
            <label>Learn Ember.js</label><button class="destroy"></button>
          </li>
          <li>
            <input type="checkbox" class="toggle">
            <label>...</label><button class="destroy"></button>
          </li>
          <li>
            <input type="checkbox" class="toggle">
            <label>Profit!</label><button class="destroy"></button>
          </li>
        </ul>

        <input type="checkbox" id="toggle-all">
      </section>

      <footer id="footer">
        <span id="todo-count">
          <strong>2</strong> todos left
        </span>
        <ul id="filters">
          <li>
            <a href="all" class="selected">All</a>
          </li>
          <li>
            <a href="active">Active</a>
          </li>
          <li>
            <a href="completed">Completed</a>
          </li>
        </ul>

        <button id="clear-completed">
          Clear completed (1)
        </button>
      </footer>
    </section>

    <footer id="info">
      <p>Double-click to edit a todo</p>
    </footer>
  </body>
</html>
```

This'll serve as a good starting point for what we want everything to look like.  Open up index.html in a browser to make sure everything checks out. 

### API

doTRoute.js is for when most of the work is done via and API and you need to just make the pretty.  So looking at the functional requirements, we'll need an API that:
1. Return list of todos - all, incomplete, and complete
2. Gives a count of todos - all, incomplete, and complete
3. Creates a new todo from a text of the todo
4. Allows a todo to be updated complete/incomplete
5. Allows all todos to be updated complete/incomplete
6. Allows a todo to be deleted
7. Gives a count of todos
8. All this is saved using browser local storage

Since the writing of such an API is beyond the scope of this lesson, I just whipped it up:

```javascript
var todoAPI = {
    todos: [],
    save: function() {
        localStorage.setItem("todos", JSON.stringify(this.todos));
    },
    load: function() {
        this.todos = JSON.parse(localStorage.getItem("todos") || "[]");
    },
    next: function() {
        max = 0; 
        for (var index = 0; index < this.todos.length; index++) {
            if (this.todos[index].id > max) {
                max = this.todos[index].id;
            }
        }
        return max+1;
    },
    find: function(id) {
        for (var index = 0; index < this.todos.length; index++) {
            if (this.todos[index].id == id) {
                return index;
            }
        }
    },
    list: function(status) {
        var list = [];
        for (var index = 0; index < this.todos.length; index++) {
            if (status === null || status == this.todos[index].status) {
                list.push(this.todos[index]);
            }
        }
        return list;
    },
    count: function() {
        var count = {
            total: this.todos.length,
            complete: 0,
            incomplete: 0
        };
        for (var index = 0; index < this.todos.length; index++) {
            count[this.todos[index].status]++;
        }
        return count;
    },
    create: function(text) {
        this.todos.push({id: this.next(),text: text, status: "incomplete"});
        this.save();
    },
    update: function(id,text,status) { 
        if (id === null) {
            for (var index = 0; index < this.todos.length; index++) {
                this.update(this.todos[index].id,text,status);
            }
        } else {
            var index = this.find(id);
            if (index !== null) {
                if (text !== null) {
                    this.todos[index].text = text;
                }
                if (status !== null) {
                    this.todos[index].status = status;
                }
                this.save();
            }
        }
    },
    destroy: function(id) {
        var index = this.find(id);
        if (index !== null) {
            this.todos.splice(index,1);
        }
        this.save();
    },
    purge: function() {
        for (var index = this.todos.length - 1; index > -1; index--) {
            if ("complete" == this.todos[index].status) {
                this.todos.splice(index,1);
            }
        }
        this.save();
    }
};
```

Save this to a file called todo.api.js in so-much-todo/js. 

## Conclusion

Feel free to compare it to the one I made at [In And Out](http://gaf3.github.io/dotroute/lessons/in-and-out) if you haven't already.

So this ends the tool box lessons, lessons for showing you what it can do.  Subsequent lessons will be more cookbook based, i.e. if you want to do this, here's how. 

And enough of this drab looking bullcrap.  Let's do something pretty. 