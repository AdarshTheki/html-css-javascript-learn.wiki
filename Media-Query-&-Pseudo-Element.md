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

### Gradient:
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
## Transitions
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

## Animation:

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

## Media Query:
Media queries are a feature of CSS that allows you to apply different styles to a
webpage based on the characteristics of the device it is being displayed on. This
can be useful for creating responsive designs that look good on a variety of
different devices, such as smartphones, tablets, and desktop computers.

**Advantages to using media queries in
your web development projects:**
1. Responsive design
2. Customized user experience
3. Improved performance
4. Enhanced accessibility
5. Simplified maintenance

----

### Media query in action

**Lecture CheckList**
1. The general syntax of Media queries.
2. Media query in action.
3. Code walkthrough.

The general syntax of media queries.
```css
@media media_target media_feature and (media_feature: value) {
   /* Style */
}
```
**Media query in action.**
-  In some cases, websites may not support small screens because the website's
functionality and features are not optimized for small screens. In such cases, the
best user experience might be achieved by providing a separate mobile-friendly
version of the message telling our website doesn’t support small screens.

----

### Writing Media Query for Different Screens

**Lecture CheckList:**
1. Why Media Queries are popular?
2. Typical Breakpoints
3. Writing media queries for different screens.
4. Code walkthrough.

**Why Media queries are popular?**
  
Media queries have become popular for several reasons:
* The increasing number of devices.
* The rise of mobile browsing.
* Improving User Experience.
* Better accessibility.
* Better Performance.
* Print Supp

**Typical Breakpoints:** There are tons of screens and devices with different heights and
widths, so it is hard to create an exact breakpoint for each device. To keep things simple you could target five groups:
```css
/* Extra small devices (phones, 600px and down) */
@media only screen and (max-width: 600px){
}

/* Small devices (portable table and large phones, 600px and up) */
@media only screen and (min-width: 600px){
}

/* Median devices (landscape table 768px and up) */
@media only screen and (min-width: 768px){
}

/* Large devices (laptop/desktop, 992px and up) */
@media only screen and (min-width: 992px){
}

/* Extra Large devices (large laptop/desktop, 1200px and up) */
@media only screen and (min-width: 1200px){
}
```

**Writing media queries for different screens:** To understand how to write media queries for different screens let's change the
background color and the text based on the screen size. So on designing this
simple webpage we will be clear on how to separate the CSS for different screen
sizes using media queries

-----

### CSS Layout

**Introduction to CSS Layout:**

It is a very important part of web design which allows the developer to position the elements
on a web page so that the web page can be visually appealing and user friendly.
In other words, we can say that it is a process of using CSS to control the position and size of
elements on a web page.

**Benefits of using CSS Layout**
1. Better presentation and structure
2. Better accessibility
3. Flexible and responsive
4. Reusability
5. Browser compatibility

**Types of CSS Layout:**
1. Normal Flow
2. Float
3. Position
4. Flex
5. Grid

*  **Normal Flow:**

   It is the default layout model in which elements are rendered in the order they are written in the HTML file. `It is the default and simplest layout model.`

* **Float:**

   Float property specifies how we can position an element within the container. Float is majorly used when we want to align elements horizontally next to each other. `These are the most used properties of float to position the element-`
   1. none
   2. left
   3. right

***😄Happy Codding🚀...***