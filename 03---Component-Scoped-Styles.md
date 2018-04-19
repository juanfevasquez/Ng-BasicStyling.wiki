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

### View Encapsulation

There's a very important concept that I briefly explained in the Readme.md file and that's Shadow DOM.
Shadow DOM is a feature that comes with Web Components, where you're allowed to encapsulate all of our html, css and javascript inside a Custom Element.  This way, the css we add to our Custom Element work only there and can't alter the styles from other custom elements or any global styles.  Remember to visit my Shadow DOM repo if you want to dig a little bit deeper into the subject.

But Shadow DOM is not yet supported by all browser and we wish we could use it in our Angular App.

Well, it happens that we can use it, in different ways.  Angular provides us lots of flexibility here by using a module called View Encapsulation.  View Encapsulation allows us to use native Shadow DOM, emulate something that kind of works like Shadow DOM or not using anything.

Let me explain by doing.  

We will start with the default option which is Emulated Shadow DOM.  Go to your card.compoent.ts and in the decorator, well... you don't have to do anything since this is the default behavior!

Ok ok, let's write it anyway, redundancy is welcome here.  Let's add this new property to our card decorator:
```
encapsulation: ViewEncapsulation.Emulated
```