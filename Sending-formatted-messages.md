Sending formatted text is easy! All the methods you need to format text will be found in the [Chat](https://github.com/AkHo1ic/EzSkype/blob/master/src/main/lombok/in/kyle/ezskypeezlife/Chat.java) class.

Example usage:

    SkypeConversation convo = ...
    convo.sendMessage(Chat.bold("This is bold text!"));

Prints: **This is bold text**

If you would like to send html that is not included in the Chat class you can just incorporate it straight into your string.

Example:

    SkypeConversation convo = ...
    convo.sendMessage("<b>This is bold text!</b>");

Prints: **This is bold text**
