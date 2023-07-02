# Introduction to media queries.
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

# Media query in action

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

# Writing Media Query for Different Screens

**Lecture CheckList:**
1. Why Media Queries are popular?
2. Typical Breakpoints
3. Writing media queries for different screens.
4. Code walkthrough.

**Why Media queries are popular?**
<p>  
Media queries have become popular for several reasons:</p>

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

# CSS Layout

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

<hr>

***😄Happy Codding🚀...***