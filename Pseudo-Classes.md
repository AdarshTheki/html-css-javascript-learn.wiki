# Pseudo Classes:

*  **Pseudo-Classes:** *Pseudo-classes are used to select elements based on their state, such as when the element is hovered over, when it has focus, or when it is the first or last child of its parent element.*

   **Most frequently used CSS Pseudo Class Selectors.**
   * hover
   * focus
   * link
   * visited
   * active
   * first-child
   * lang
   * nth-child()

*  **Pseudo Elements:** *CSS allows developers to create special types of selectors called pseudo-elements, which can be used to style specific parts of an HTML element.*

   **Some of the Pseudo-Elements are:**
   * ::first-line
   * ::first-letter
   * ::after
   * ::before
   * ::marker
   * ::selection

* **CSS Specificity:** *CSS Specificity is a fundamental concept in CSS that determines which CSS styles will be applied to an HTML element. Understanding how specificity works is crucial for creating well-structured and maintainable CSS code.*

| Selector Type | Specificity value | Example|
|:-------------|:----:|:----|
| ID | 100 | `#myid` |
| Class, Attributes | 10 | `.myclass` , `[type='text']` , `:hover` |
| Element and Pseudo element | 1 | `Div` , `::before` |

<p align="center">X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X</p>

# Gradient:
**List of Content:**
1. Gradient
2. Linear gradient
3. Radial gradient
4. Conic gradient

**Gradient**
*It lets you display smooth transitions between two or more specified colors.*

**CSS defines three types of gradients:**
```css
/* Linear Gradients (goes down/up/left/right/diagonally) */
background-image: linear-gradient(direction, color-stop1, color-stop2, ...);

/* Radial Gradients** (defined by their center) */
background-image: radial-gradient(shape size at position, start-color, ...,last-color);

/* Conic Gradients** (rotated around a center point) */
```

<p align="center">X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X</p>

# Transitions
*CSS transitions allow you to change property values smoothly, over a given duration.* To create a transition effect, you must specify two things:
* the CSS property you want to add an effect to
* the duration of the effect

***Note:** If the duration part is not specified, the transition will have no effect, because the
default value is 0.*
```css
transition-property: all;
transition-duration: 3s;
transition-timing-function: ease-in-out;
transition-delay: 1s;
/* shorthand property */
transition: <property> <duration> <timing-function> <delay>;
```

<p align="center">X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X</p>

# Animation:

**@keyframes Rules:**
```css
@keyframes example {
   from { background-color: blue; left: 0px; }
   to { background-color: yellow; left: 200px; }
}
@keyframes example {
   0% { 
      background-color: yellow;
      left: 0px; }
   50% { 
      background-color: blue;
      left: 200px; top: 0px;  }
}
```

**Animation Shorthand Property:** Look at the animation mentioned in the div below:
```css
div {
   animation-name: example;
   animation-duration: 5s;
   animation-timing-function: linear;
   animation-delay: 2s;
   animation-iteration-count: infinite;
   animation-direction: alternate; 
   /* shorthand we will use the following: */
   animation: example 5s linear 2s infinite alternate;
   
   animation-fill-mode: none|forwards|backwards|both }
```
<p align="center">X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X - X</p>

***😄Happy Codding🚀...***