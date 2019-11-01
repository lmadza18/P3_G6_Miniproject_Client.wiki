**OSC_Class**
This class is for handling client-server communication. It sets up a OSC Listener which detects incoming
messages and calls a specific method depending on the content of the message.
Furthermore, it is used to send message to the server.

**IPWindow_Class**
This class the first screen in the program where your need to enter the IP address you want to join.

**Instrument_Picker_Window**
This class a window  where the the player is able to pick a band avatar.

**Note_Class**
This class is used for playing a single sample. Each instrument has an array of Note objects.

**StageSpot_Class**
The stagespot class makes object for each spot on the stage and handles everything that is included in the stagespot
This includes the button and the bandplayer and all interactions the those objects

**StageSpotButton**
This class handling the construction and graphical properties of the stagespot button

**BandPlayer**
This class is used to keep track which stagespots are taken, and what instrument are the client chose.
Furthermore, if the bandplayer were created locally or by another client.

**Instrument**
This class is used for choosing instrument and based on this loading different Strings into a map of type Note.
Furthermore, this class is detecting key operations by the user; keyPressed and keyReleased.

**Main**
This is the Main class, the launch method starts the overridden start-method which sets up the GUI

**RootUI**
This class sets up the graphical interface of the program.
