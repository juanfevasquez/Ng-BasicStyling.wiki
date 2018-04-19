[Go to previous page](https://github.com/juanfevasquez/Ng-BasicStyling/wiki/02---Global-Styles)

On branch: **demo/component-scoped-styles**

We learned how to work with global styles.  Remember that when adding all of your app styles into your main style.css file, you're allowing everything to be global.

Here we are going to change that adding some properties and files to our app and card files.

In our app.component.ts file, inside our @Component decorator we will add the following property:
```
styleUrls: ['./app.component.css']
```
What we're telling Angular is: hey, I want to add my css files for this piece of the app in this new file called app.component.css.
Hence you must create a new css file under app folder with the mentioned name.

There we will paste part of our css code that was inside of style.css

IMAGE PENDING

For our card we are doing the same.  We go into our card folder and create a new css file called card.component.css and cut/paste our card styles from styles.css.  Inside of card.component.ts we add the new property to the decorator:
```
styleUrls: ['./card.component.css']
```
Now run ng serve and let's see what Angular-cli/Webpack injects for us

You should see something like this:

IMAGE PENDING

We have 3 style tags injected in our head.
The first one belongs to styles.css.  The second belongs to app and the third are the styles from our card component.

But what are these?

IMAGE PENDING

## View Encapsulation