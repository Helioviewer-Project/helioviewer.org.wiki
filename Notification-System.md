# Notification System
![image of notifications that appear on helioviewer.org](https://github.com/Helioviewer-Project/helioviewer.org/assets/94071409/0380206a-dc4e-49dd-8eaf-b25b80db674d)

## About

The notification system on Helioviewer.org is used to notify users about events that have occurred during use of the application.
Examples are notifying the user when a screenshot or movie is generated. Another example is when a user visits helioviewer.org for
the first time, a notification appears asking them if they would like to start the interactive tutorial.

## Details

The plugin [jGrowl](https://github.com/stanlemon/jGrowl/tree/2814f863b637d1b38741a37751725abc4e916c3f) is to display notifications

### API

jGrowl is wrapped with a **Message Console** interface which can be used to display messages.
An instance of this interface exists at `helioviewer.messageConsole` which can be accessed anywhere in the application.
See the [Message Console Class](https://github.com/Helioviewer-Project/helioviewer.org/blob/main/resources/js/UI/MessageConsole.js) for more details.