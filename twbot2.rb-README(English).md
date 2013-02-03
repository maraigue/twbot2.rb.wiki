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

*   [[Constructors|Twbot2.rb references (constructors and program running)]]
    *   `Twbot.create` - Creates an instance of Twbot
    *   `Twbot.new` - Creates an instance of Twbot and run an action
*   [[Running bot program|Twbot2.rb references (constructors and program running)]]
    *   `Twbot#cui_menu` - Generates a CUI menu for program running
    *   `Twbot#run{ ... }` - Runs the specified block
    *   `Twbot#load_tweet{ ... }` - Runs the specified block returning a list of tweets
    *   `Twbot#post_tweet` - Post a tweet loaded in `Twbot#load_tweet`
*   [[Variables for writing bot definitions|Twbot2.rb references (bot information)]]
    *   `@config` - Contents in the configuration file
    *   `@logmsg` - Log message to be stored in log file
    *   `@list` - List name of tweets
*   [[Methods for writing bot definitions|Twbot2.rb references (bot information)]]
    *   `Twbot#user_registered?` - Examines whether specified user is registered in the configuration file
    *   `Twbot#auth_http` - Retrieves OAuth-authenticated HTTP accessor
    *   `Twbot#get_followers`, `Twbot#get_followers_ids` - Retrieves followers
    *   `Twbot#get_friends`, `Twbot#get_friends_ids` - Retrieves friends
    *   `Twbot#follow_by_screen_name`, `Twbot#follow_by_user_id` - follows a user
    *   `Twbot#unfollow_by_screen_name`, `Twbot#unfollow_by_user_id` - follows a user
    *   `Twbot#following_status` - Retrieves whether the authenticated user follows/is followed by another user
*   [[Utilities|Twbot2.rb references (utilities)]]
    *   `Twbot.remove_reply` - Removes replying format from a text ("Hi, @h_hiro_" -> "Hi, @ h_hiro_")
    *   `Twbot.user_details` - Retrieves detailed user information from a list of user IDs
    *   `Twbot.truncate_to_length` - Truncates the end of the string if it is longer than specified length
