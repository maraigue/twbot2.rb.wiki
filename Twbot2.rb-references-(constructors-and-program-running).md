[[twbot2.rb README(English)]] > Twbot2.rb references (constructors and program running)

# Constructors

## Twbot.create(config_file, log_file = nil, list = '', keep_config = false, test = false)

Creates an instance of Twbot.
* config_file: Name of a file storing configurations. Non-existing file can be specified (newly created).
* log_file: Name of a file storing execution log. Non-existing file can be specified (newly created).
* list: List name of tweets. By default, tweets loaded in "load" mode and posted in "post" mode (see `Twbot#cui_menu`) are stored in only one list by default. You can switch two or more lists by naming them by this option.
* keep_config: If the value is true, the configuration file is not updated after running the program. (As a result, for example, a tweet stored in the file remains after it is posted to Twitter.)
* test: If the value is true, tweets are not posted to Twitter (only log messages are shown).

## Twbot.new(mode, config_file, log_file = nil, list = '', keep_config = false, test = false)

Runs `Twbot.create` and then move to the specified `mode` (`Twbot#cui_menu()` for details of the modes).

# Running bot program

## Twbot#cui_menu{ ... }

Generates a CUI menu for the followings:
* Registering a user into the configuration file
* Running given program in the block (`{ ... }` part) to generate tweets
* Just running given program in the block
* Posting tweets stored in the configuration file

See the [[example program|twbot2.rb README(English)]] for typical behaviors.

The method assumes the script is executed with one or more mode strings. The modes are as follows:
* init: Initializes the configuration file by an authenticated user. (Browser needed)
* add[=USER]: Adds an authenticated user to the configuration file. (Browser needed)
* refresh[=USER]: Same as "add[=USER]", but always tries authentication even if the USER is in the configuration file.
* default[=USER]: Set the default authenticated user as USER.
* run: Just runs specified block. Equivalent to `Twbot#run{ ... }`.
* load: Runs specified block as a Twitter bot definition. See `Twbot#load_tweet` for details.
* post[=COUNT]: Posts tweets stored by "load" mode.

In the given block, some special variables are available. See "Special variables to write user-defined programs" section.

## Twbot#run{ ... }

Just runs specified block.

In the given block, some special variables are available. See "Special variables to write user-defined programs" section.

## Twbot#load_tweet{ ... }

Runs specified block as a Twitter bot definition.

The returned values (must be an array) are stored as tweets into the configuration file. Each array value must be one of the followings:
* A string: Regarded as a tweet.
* An array `[str, num]`: Regarded as a tweet `str` replying to the tweet of ID `num`.
* A hash: Regarded as an HTTP request for the Twitter REST API "[statuses/update](https://dev.twitter.com/docs/api/1.1/post/statuses/update)". For example, returning `[{:status => "TEST", :in_reply_to_status_id => 12345}, {:status => "FOO", :in_reply_to_status_id => 67890}]` in the block is equivalent to returning `[ ["TEST", 12345], ["FOO", 67890] ]`

In the given block, some special variables are available. See "Special variables to write user-defined programs" section.

In old bot style (also available in twbot2 v0.20 or before), you may define the behavior by inheriting `Twbot` class and override the method `load_data`. See sample scripts.
