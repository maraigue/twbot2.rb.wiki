[[twbot2.rb README(English)]] > Twbot2.rb references (utilities)

# Utilities

## TwBot.set_consumer(key, secret, site = 'https://api.twitter.com')

Replaces a consumer token used by TwBot2.rb with [a new token you registered in Twitter](https://dev.twitter.com/apps).
By default, a consumer token for TwBot2.rb is used.

    TwBot.set_consumer("1234567890", "ABCDEFGHIJKLMNOPQRSTUVWXYZ")

## TwBot.remove_reply(str)

Separates reply string ("@USERNAME") into "@ USERNAME" in `str` to avoid unintended replies.  
If a block is given, the USERNAME is given to the block, and the separations are conducted only if the result of the block is true.

    TwBot.remove_reply("Hi, @h_hiro_") # => "Hi, @ h_hiro_"

## TwBot.user_details(id_list, auth = auth_http())

Retrieves detailed user information from a list of user ID numbers.  
Mainly used to convert results from `[[TwBot#get_followers_ids|Twbot2.rb references (bot information)]]` and `[[TwBot#get_friends_ids|Twbot2.rb references (bot information)]]` on demand.

## TwBot.truncate_to_length(max_length, source, footer = "")

Truncates the end of the string if it is longer than specified length.  
`footer` will be added only if the truncation is conducted, where the resulted string length is at most `max_length` (including `footer`).

    TwBot.truncate_to_length(5, "foobar", "...") #=> "fo..."
    TwBot.truncate_to_length(7, "foobar", "...") #=> "foobar"
