# What is CSS?

CSS stands for Cascading Style Sheets. It usually uses for defining layouts of HTML. for example, CSS covers fonts, colors, margin, lines, height, weight, background images, advanced positions and many other things. Just wait and see!

CSS can save a lot of work. it can control the layout of multiple web pages all at once by external stylesheets that are stroed in CSS files. 

CSS is easy to learn and understand but it provides powerful control over the presentation of an HTML document. 
We will use it mainly for the design of our GUI screen, since CSS is supported by JavaFX platform. 

# Design JavaFX Application Using CSS
* First, you need to create a CSS stylesheet. Style sheets contain style definitions that control the look of user interface elements. Using CSS in JavaFX applications is similar to using CSS in HTML. JavaFX CSS are based on the W3C CSS version 2.1 specification (available at [here](http://www.w3.org/TR/CSS21/)) with some additions from current work on version 3 of the specification and some extensions that support specific JavaFX features.

* for the start, you can use the default CSS style sheet. The default style sheet for JavaFX applications is caspian.css, which is found in the JavaFX runtime JAR file, jfxrt.jar. This style sheet defines styles for the root node and the UI controls. To view this file, go to the \jre\lib directory under the directory in which the Java Development Kit 8 (JDK) is installed in your computer. There is another way to extract the following file from the JAR using this command in console prompt:
`jar xf jfxrt.jar com/sun/javafx/scene/control/skin/caspian/caspian.css`

Using the default caspian stylesheet, you'll get design looked like this:
![](https://s30.postimg.org/ohmefn51t/example.png)



On that stylesheet, you can add/change some properties on your own.

# For More Info
You can use the additional resources:
* [http://docs.oracle.com/javafx/2/api/javafx/scene/doc-files/cssref.html](In-depth guide on the syntax of JavaFX stylesheet)
* [Styling your UI controls](http://docs.oracle.com/javafx/2/ui_controls/jfxpub-ui_controls.htm)
* [http://docs.oracle.com/javafx/2/layout/style_css.htm](Style your layouts)