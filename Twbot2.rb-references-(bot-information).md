# Variables

## @config

The variable stores all contents in the configuration file as a `Hash`.  
You can store data used by user-defined programs kept for future program running, mainly in the block of `Twbot#cui_menu`, `Twbot#load_tweet` and `Twbot#run`. (See sample codes.)  
Note that the change on the variable is NOT stored in the configuration file when the blocks given to the methods above ends with an exception.

## @logmsg

You can output a log message by changing or appending to the value.

    if foo.messages.empty?
        @logmsg << "No message retrieved."
    else
        @logmsg << "#{foo.messages.size} messages added."
    end
    return foo.messages

## @list

Stores the key of @config representing the tweet list, including the list name (see `[[Twbot.create|Twbot2.rb references (constructors and program running)]]` section for details).
	
Thus, `@config[@list]` represents the list of tweets to be tweeted in the next "post" mode (see `[[Twbot#cui_menu|Twbot2.rb references (constructors and program running)]]` section).
