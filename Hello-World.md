If you aren't familiar with React, or have little experience with node.js, creating a simple **Hello, World** from the [React starter kit](https://github.com/kriasoft/react-starter-kit) can be daunting. This tutorial will show you how to create pages, components, and routes to help you understand the starter kit a little better.

Before we get started, if you haven't cloned the project yet, follow the instructions in the React starter kit's [getting started instructions](https://github.com/kriasoft/react-starter-kit/blob/master/docs/getting-started.md), and start the server by running the following command:

```bash
$ npm start
```

Now, you should be able to navigate to [http://localhost:3000/](http://localhost:3000/) and see the default page. At the time of this writing, the index page looked like this:

![React starter kit home page](http://i.imgur.com/R8j9io8.png)

So, what do we need to do to create a new page, that displays the text **Hello, World!**? First, we need to add a route. In the `src/routes/index.js`, you will see a bunch of import statements at the top.

```javascript

// Child routes
import home from './home';
import contact from './contact';
import login from './login';
import register from './register';
import content from './content';
import error from './error';
```

As you can see from the above statements, pages are segmented into separate directories in the `src/routes/` directory. Each directory contains a minimum of three files (`index.js`, `<Page.scss>`, `<Page.js>`:


```
.
..
└── /src/
│   └── /routes/                    # Page/screen components along with the routing information
|   |   └── <page>                  # Directory containing other files related to the page
|   |   |   ├── index.js            # Exports the route and action for a page
|   |   |   ├── <Page.js>           # Contains the layout of the page
|   |   |   └── <Page.scss>         # Contains style information for the page
```


So, lets create a directory called `hello` to store our new code.

```bash
$ cd src/routes
$ mkdir hello
$ cd hello && touch index.js Hello.js Hello.scss
```

Now, we have the following directory structure in `src/routes`.

```
└── /src/
│   └── /routes/
|   |   └── hello/
|   |   |   ├── index.js
|   |   |   ├── Hello.js
|   |   |   └── Hello.scss
```

As mentioned above, `index.js` should export an object containing a path and an action. Add the following code to `index.js`.

```javascript
import React from 'react';
import Hello from './Hello';

export default {
    
    path: '/hello',
    action() {
        
        return <Hello />
        
    },
    
};
```

The `import` statements are pretty self explanatory, but if you want more information about this syntax, see the docs [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import). Also, the `action` function in the exported object is an example of shorthand property names, available in [ECMAScript 2015](https://babeljs.io/docs/learn-es2015#enhanced-object-literals). In other words, this code:

```javascript
{
    action: function action() {}
}
```

is equivalent to:

```javascript
{
    action() {}
}
```

Now, lets open up `Hello.js' and add the following code.

```javascript
/* Hello.js*/
import React from 'react';
import withStyles from 'isomorphic-style-loader/lib/withStyles';
import s from './Hello.scss';

function Hello(props, context) {

    return (
        <div className={s.root}>
          <div className={s.container}>
            <h1 className={s.contentTitle}>Hello, World</h1>
            <p>Example page!</p>
          </div>
        </div>
  );
    
}

export default withStyles(s)(Hello);
```

The above code defines a function named `Hello`, which simply returns the structure of our component. The `withStyles` decorator allows us to import any css rules from our Sass file, `Hello.scss`, and apply these styles to our component. 

Now, open `Hello.scss` and add the following style rules:

```css
/* Hello.scss */
@import '../../components/variables.scss';

.root {
  padding-left: 20px;
  padding-right: 20px;
}

.container {
  margin: 0 auto;
  padding: 0 0 40px;
  max-width: 380px;
}

.contentTitle {
  color: steelblue;
}
```

Now that we have the structure, styles, and export object defined for our new page, we simply need to add the route to the `src/routes/index.js` page. First, import the route (see the last import statement), and then in the export object, add the imported object into the `children` array.

```javascript
// Child routes
import home from './home';
import contact from './contact';
import login from './login';
import register from './register';
import content from './content';
import error from './error';
import hello from './hello';

export default {

  path: '/',

  children: [
    home,
    contact,
    login,
    register,
    hello,    // new route!
    content,
    error,
  ],

  async action({ next, render, context }) {
    const component = await next();
    if (component === undefined) return component;
    return render(
      <App context={context}>{component}</App>
    );
  },

};
```

Finally, you should be able to visit [http://localhost:3000/hello](http://localhost:3000/hello) and see your new page.