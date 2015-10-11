# Getting started

###1. Creating the Skype instance
First enter your Skype login username and password


    // Enter the Skype login info here and login
    // The 1 is how many threads we want for packet IO, 1 should be fine for now
    EzSkype ezSkype = new EzSkype(new SkypeCredentials("username", "password"), 1);

    // Send the login information to Skype and start all threads
    ezSkype.login();

###2. Listen for events

Create an event handler and register it

    // Create a public method with 1 parameter that implements SkypeEvent
    // Called when a new message is received from Skype
    public void onMessage(SkypeMessageReceivedEvent event) {
	    String message = e.getMessage().getMessage(); // Get the message content
	    
	    // If the message equals "ping" we will send a reply pong!
	    if (message.equals("ping") {
		    // Send a message to the conversation where the message was recieved
		    e.reply("pong!"); 
	    }
    }

Then in your login method add
    
    ezSkype.getEventManager().registerEvents(this);

###3. Events

All the events can be found [here](https://github.com/AkHo1ic/EzSkype/tree/master/src/main/lombok/in/kyle/ezskypeezlife/events) 

###4. Full example

For a full example please go [here](https://github.com/AkHo1ic/EzSkype/blob/master/src/test/java/TestSkypeBot.java)