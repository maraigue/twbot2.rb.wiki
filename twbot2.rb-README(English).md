## About twbot2.rb

**twbot2.rb** is a Twitter bot framework combined with OAuth token manager.

Since version 0.21, the program was remade to be used non-Twitter-bot Twitter program, where twbot2.rb works as only an OAuth token manager.

## Example

We have only to define what the bot tweets as the following format:

    $ cat greeting_bot.rb
    
    require "./twbot2"
    TwBot.create("config-file.yml", "log-file.log").cui_menu do
      # Define what the bot tweets here
      tweet_list = ["Good morning", "Good afternoon", "Good evening"]
      [tweet_list[rand(tweet_list.size)]] # return as an array
    end

To add the content to be tweeted to the configuration file, call with the parameter "load".

    $ ruby greeting_bot.rb load
    
    Running mode 'load'...
    [2000-00-00 00:00:00 +0000]
    [cui_menu:mode=load]

To post a tweet stored in "load" mode, call with the parameter "load".

    $ ruby greeting_bot.rb post
    
    Running mode 'post'...
    [2000-00-00 00:00:00 +0000]
    [cui_menu:mode=post]<Error in updating> A String (user name) or Hash
    (parameters) is required as the argument (NilClass given)
    * Perhaps you have not finished authentication. Try 'greeting_bot.rb init' to
    register the default user.
    ArgumentError: A String (user name) or Hash (parameters) is required as the
    argument (NilClass given)
    * Perhaps you have not finished authentication. Try 'greeting_bot.rb init' to
    register the default user.
    (snipped)

However, it fails since no user is registered in the configuration file yet. So let's initialize the configuration file with a default user.

    $ ruby greeting_bot.rb init
    
    Running mode 'init'...
    ============================================================
    Here I help you register your bot account to the setting file.
    Please prepare a browser to retrieve OAuth tokens.
    
    Input the screen name of your bot account.
    ============================================================
    User name >h_hiro_
    ============================================================
    To retrieve OAuth token of user "h_hiro_":
    (1) Log in Twitter with a browser for user "h_hiro_".
    (2) Access the URL below with same browser:
        https://api.twitter.com/oauth/authorize?oauth_token=****
    (3) Check the application name is "twbot2.rb" and
        click "Allow" link in the browser.
    (4) Input the shown number (PIN number).
        To cancel, input nothing and press enter key.
    ============================================================
    PIN number >*******
    User "h_hiro_" is successfully registered.
    Default user is set to @h_hiro_.
    [2000-00-00 00:00:00 +0000]
    [cui_menu:mode=init]

Then try again "post" mode. A tweet will be appear in Twitter.

    $ ruby greeting_bot.rb post
    
    Running mode 'post'...
    [Updated!] Good afternoon
    [2000-00-00 00:00:00 +0000]
    [cui_menu:mode=post](A tweet has been posted)

## Reference

### Constructors

#### Twbot.create(config_file, log_file = nil, list = '', keep_config = false, test = false)

Creates an instance of Twbot.
* config_file: Name of a file storing configurations. Non-existing file can be specified (newly created).
* log_file: Name of a file storing execution log. Non-existing file can be specified (newly created).
* list: List name of tweets. By default, tweets loaded in "load" mode and posted in "post" mode (see `Twbot#cui_menu`) are stored in only one list by default. You can switch two or more lists by naming them by this option.
* keep_config: If the value is true, the configuration file is not updated after running the program. (As a result, for example, a tweet stored in the file remains after it is posted to Twitter.)
* test: If the value is true, tweets are not posted to Twitter (only log messages are shown).

#### Twbot.new(mode, config_file, log_file = nil, list = '', keep_config = false, test = false)

Runs `Twbot.create` and then move to the specified `mode` (`Twbot#cui_menu()` for details of the modes).

### Running bot program

#### Twbot#cui_menu{ ... }

Generates a CUI menu for the followings:
* Registering a user into the configuration file
* Running given program in the block (`{ ... }` part) to generate tweets
* Just running given program in the block
* Posting tweets stored in the configuration file
See the example above.

The method assumes the script is executed with one or more mode strings. The modes are as follows:
* init: Initializes the configuration file by an authenticated user. (Browser needed)
* add[=USER]: Adds an authenticated user to the configuration file. (Browser needed)
* refresh[=USER]: Same as "add[=USER]", but always tries authentication even if the USER is in the configuration file.
* default[=USER]: Set the default authenticated user as USER.
* run: Just runs specified block. Equivalent to `Twbot#run{ ... }`.
* load: Runs specified block as a Twitter bot definition. See `Twbot#load_tweet` for details.
* post[=COUNT]: Posts tweets stored by "load" mode.

In the given block, some special variables are available. See "Special variables to write user-defined programs" section.

#### Twbot#run{ ... }

Just runs specified block.

In the given block, some special variables are available. See "Special variables to write user-defined programs" section.

#### Twbot#load_tweet{ ... }

Runs specified block as a Twitter bot definition.

The returned values (must be an array) are stored as tweets into the configuration file. Each array value must be one of the followings:
* A string: Regarded as a tweet.
* An array `[str, num]`: Regarded as a tweet `str` replying to the tweet of ID `num`.
* A hash: Regarded as an HTTP request for the Twitter REST API "[statuses/update](https://dev.twitter.com/docs/api/1.1/post/statuses/update)". For example, returning `[{:status => "TEST", :in_reply_to_status_id => 12345}, {:status => "FOO", :in_reply_to_status_id => 67890}]` in the block is equivalent to returning `[ ["TEST", 12345], ["FOO", 67890] ]`

In the given block, some special variables are available. See "Special variables to write user-defined programs" section.

### Special variables to write user-defined programs

#### @config

The variable stores all content in the configuration file as a `Hash`.  
You can store data used by user-defined programs kept for future program running, mainly in the block of `Twbot#cui_menu`, `Twbot#load_tweet` and `Twbot#run`. (See sample codes.)  
Note that the change on the variable is NOT stored in the configuration file when the blocks given to the methods above ends with an exception.
