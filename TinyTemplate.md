Clypboard and Lycensed use a small coffeescript library called TinyTemplate to render client-side HTML templates. It's rather opinionated and intrusive, but easy to use and very fast. 

Basically, TinyTemplate defines a global function for each HTML tag that it can render (nearly all of them). You call these functions from inside a tinyTemplate function declaration to declare a template. Once created, the template function can be called - with optional arguments - to generate an HTML string. 

Here's a basic example:

```coffeescript
# declare the template
myTemplate = tinyTemplate (user) ->
    div '.user', data: {id: user.id}, ->
        div '.name', user.name
        a '.profile', href: "/users/#{user.id}/profile", "Profile"

# generate some HTML
html = myTemplate {id: '123', name: 'Bob Johnson'}
# "<div class='user' data-id='123'><div class='name'>Bob Johnson</div><a href="/users/123/profie">Profile</a></div>"
```

Each tag function accepts one to three arguments:
 * A CSS selector string that can include dotted class names and/or a hashed id - this is required for all tags (but can be an empty string).
 * An object containing attributes to apply to the tag - this is entirely optional. The object can contain nested objects and will generate the attributes by joining them with dashes (e.g. data: {id: '123'} will generate data-id='123').
 * A function literal or a string. If it's a string, it will be the text content of the tag. If it's a function, it allows you to nest other tags inside of the current one. These are both optional. 
 * If only two arguments are passed to the tag function, the last one will be used as the function/content one (i.e. the middle attributes object is ignored).

**NOTE**: while all other tag functions are exactly the same as their corresponding tag, the `<i>` tag is generated with the _icon_ function instead. If you use `<i>` tags for anything other than icons, well, don't. 
