In order to load conversations from Skype faster EzSkype will not load all of a users data on startup.
This means that all the fields except the username will be empty.

In order to load a users details you must call SkypeUser#fullyLoad

Example:

    SkypeUser skypeUser = ...
    if (!skypeUser.isFullyLoaded()) {
	    System.out.println("User is not fully loaded");
	    System.out.println("Loading user...");
	    skypeUser.fullyLoad();
	    System.out.println("Loaded!");
    }

It is good to run SkypeUser#fullyLoad before you try to access user fields that are not the username