[Go to previous page](https://github.com/juanfevasquez/Ng-BasicStyling/wiki/01---Intro)

## Managing your styles from global files.

On branch: **demo/global-styles-in-angular**

If you check the src folder you'll find the following structure:



Our app consists of our app wrapper component and a child component called card.

You'll see that the only css file available is found inside of the root folder (src).  Inside of this css file I added all of the styles and they work globally, the same way with any other regular web page.

### The caveat

When creating our build and deploying to production, the styles.css file is not added to our html using the link tag as we would normally bind a stylesheet.  Instead, the style tag is injected in our head at runtime.

PASTE IMAGE HERE