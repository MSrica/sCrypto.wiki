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

## Implementations in code
  ### Main components
  To make the main login/registration page, TextFields, PasswordFields and Buttons were used. 
* TextFields were used for user input that should be visible to the user while the input action is occuring.
* PasswordFields were used for user input that should visually stay hidden at all times (sensitive or personal information).
* Buttons were used for interaction with the database and, ultimately, letting the user access the main screen where they can initialize some functionality.

  The main screen, where the user just needs to input some information for the program to use, consists of two ComboBoxes, two Buttons and a XYChart.
* The ComboBoxes function as the users input method for declaring which currency and interval is desired.
* The Buttons function: one for initializing the trading function with the desired information, and one for logging out and leaving the main scene.
* The Charts function is very limited considering the user first has to start the transaction process for it to display information relevant to the users choices. The graphs implementation is also not finished considering it should have a different appearance (in the form of "candlesticks") which has turned out to be a challenging task considering how the functionality was implemented.

  ### Implementation of the database
Connection the database with the GUI was a smooth process. The database was projected to be easily implemented, with implemented feedback for the user to view on the interface.

  ### Main issues
1. Communication considering the integration of the strategy part with the GUI didn't run smoothly and so the integration is not even remotely optimal. A lot of issues weren't handled and the user gets zero feedback on any occurrences that transpire in the background. All of this was caused, as mentioned, by the lack of communication and no forethought on the strategy part of the project (it was projected to suit manual use with console feedback, while no actual feedback is given to the program itself).

2. Also, the strategy part of the project didn't handle closing the binance client, nor terminating any process automatically, which forced me to implement a System.exit() function on logout (logs the user out, but also closes the entire program, forcing the client to close). 

3. Considering the GUI, an enormous problem was finding examples and finished, pre-made packages that contain any usage documentation or clarification. One example would be the custom chart package (ultimately not used in the project) and many other community-made packages that I tried out and couldn't properly implement for our needs.

4. Considering the sheer amount of computing power and memory the whole project requires, the idea of outputting as much information to the user in a GUI-console hybrid turned out to cause staggering/lagging of the entire window.
  
  