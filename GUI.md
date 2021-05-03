# Graphical User Interface

## JavaFX
  The JavaFX library was chosen because it fulfilled all the basic requirements this project needs. According to it's official site description  ( [JavaFX](https://openjfx.io/) ): JavaFX is an open source, next generation client application platform for desktop, mobile and embedded systems built on Java. It is a collaborative effort by many individuals and companies with the goal of producing a modern, efficient, and fully featured toolkit for developing rich client applications.
  
## Advantages of using JavaFX
  ### Scene Builder
  Another reason for using JavaFX is its apparent ease of use, or rather, its Scene Builder integrated tool. It allows the user to create layouts in a separate GUI and handles the fxml file accordingly. Then, the added features can be manipulated using regular controllers.
  ### Documentation
  The library is documented by its developers, but also by the community that uses it. 
  
[Official docs](https://openjfx.io/openjfx-docs/) | [Community docs](https://fxdocs.github.io/docs/html5/)
  ### CSS
  Using a CSS file for general styling purposes makes reading and writing the GUI part of the program immensely easier to understand and follow. It allows for separation between the main features (such as buttons, text forms,...) and styling preferences (such as colors, paddings, borders,...). 
  
## Issues to be aware of
  ### Library and VM inclusion
  Although all of this is documented in the official docs, it is important to mention that the user must include the JavaFX library, and the path environment variables, manually. It is an issue we have encountered while including JavaFX in our preferred IDE, IntelliJ, and have found the solution in the documentation, albeit somewhat hidden. 

The fix can be found here in the docs: [JavaFX with IntelliJ docs](https://openjfx.io/openjfx-docs/#IDE-Intellij) 

Or in video format on YouTube: [JavaFX with IntelliJ YT](https://www.youtube.com/watch?v=BHj6zbH3inI&t=523s)

Afterwards, we avoided this by including JavaFX library as Maven dependency.
  
  