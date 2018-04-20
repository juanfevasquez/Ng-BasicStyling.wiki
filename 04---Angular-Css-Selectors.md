[Go to Previous Page](https://github.com/juanfevasquez/Ng-BasicStyling/wiki/03---Component-Scoped-Styles)

## Angular Special Css Selectors (Shadow DOM selectors)

Working with a simulated Shadow DOM functionality (Emulated View Encapsulation) brings a new set of challenges.  Some of these challenges are easy to solve thanks to the Shadow DOM Css selectors.  These selectors allow us to work with more precision within our encapsulated css and even react to changes outside the scope of our component like for example, how would our encapsulated component's styles change if a global theme variable was changed? 

With Shadow DOM selectors we can still allow our global css to influence the behavior of our scoped styles, let's see the different selectors that exist:

### :host
If you want to add styles to the root of your component, you have to use :host to point to it.  For example, in our card.component.css, we want to add to our root tag, <app-card>, some styles.  We can't just say app-card{...}, no no.  :host is here to help us with that
```
:host {
  position: relative;
  width: 100%;
  max-width: 300px;
  padding: 5px;
  margin: 0 5px 15px;
  background-color: white;
}
```
