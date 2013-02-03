[[twbot2.rb README(English)]] > Twbot2.rb references (utilities)

# Utilities

## Twbot.remove_reply(str)

Separates reply string ("@USERNAME") into "@ USERNAME" in `str` to avoid unintended replies.  
If a block is given, the USERNAME is given to the block, and the separations are conducted only if the result of the block is true.

    Twbot.remove_reply("Hi, @h_hiro_") # => "Hi, @ h_hiro_"

## Twbot.user_details(id_list, auth = auth_http())

Retrieves detailed user information from a list of user ID numbers.  
Mainly used to convert results from `[[Twbot#get_followers_ids|Twbot2.rb references (bot information)]]` and `[[Twbot#get_friends_ids|Twbot2.rb references (bot information)]]` on demand.

## Twbot.truncate_to_length(max_length, source, footer = "")

Truncates the end of the string if it is longer than specified length.  
`footer` will be added only if the truncation is conducted, where the resulted string length is at most `max_length` (including `footer`).

    Twbot.truncate_to_length(5, "foobar", "...") #=> "fo..."
    Twbot.truncate_to_length(7, "foobar", "...") #=> "foobar"
