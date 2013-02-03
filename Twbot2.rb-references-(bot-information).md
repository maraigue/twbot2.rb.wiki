[[twbot2.rb README(English)]] > Twbot2.rb references (bot information)

# Variables for writing bot definitions

## @config

The variable stores all contents in the configuration file as a `Hash`.  
You can store data used by user-defined programs kept for future program running, mainly in the block of `Twbot#cui_menu`, `Twbot#load_tweet` and `Twbot#run`. (See [[sample codes|twbot2.rb README(English)]].)  
Note that the change on the variable is NOT stored in the configuration file when the blocks given to the methods above ends with an exception.

You should not include slashes (`/`) in user-defined Hash keys since they are reserved for the library.  
There are some examples of keys used in the library:
*   `@config["login/"]`: Default user of posting tweets and retrieved by `Twbot#auth_http`.
*   `@config["data/"]`: Default list storing tweets to be posted.
*   `@config["users/USERNAME"]`: OAuth token for USERNAME.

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

# Methods for writing bot definitions

## Twbot#user_registered?(user)

Examines whether specified `user` is registered in the configuration file.

## Twbot#auth_http(user = @config["login/"])

Retrieves OAuth-authenticated HTTP accessor.  

    # Retrieves a user's timeline with authenticated as the default user
    # Do not forget ".body" at the end!
    timeline_result_json = auth_http.get("/1.1/statuses/user_timeline.json?screen_name=h_hiro_&count=40").body
    # Post a tweet with authenticated as @h_hiro_
    tweet_result_json = auth_http("h_hiro_").post("/1.1/statuses/update.json", {:status => "Hello!", :in_reply_to_status_id => "12345678901234567890"}).body

The returned object is an instance of `OAuth::AccessToken` defined in [[Ruby OAuth GEM|http://oauth.rubyforge.org/]]. See details for the page.

## Twbot#get_followers(auth = auth_http())

Retrieves followers of the authenticated user `auth`.

The result is returned by a Hash of following format:

    {:result => ["user1", "user2", ...],
     :gained_result => ["user1", "user2", ...],
     :id => [id1, id2, ...],
     :gained_id => [id1, id2, ...],
     :error => [exception1, exception2, ...]}

`:result` and `:gained_result` represent the screen names, while `:id` and `:gained_id` represent the users' ID numbers.

If too many errors occurs during retrieving the followers, `nil` will be stored for the keys `:result` and `:id` are both, while partial results will be stored for the keys `:gained_result` and `:gained_id`.

## Twbot#get_followers_ids(auth = auth_http())

The same as `Twbot#get_followers`, however, only ID numbers are obtained.

The method is prepared since `get_followers` can retrieve at most 1,500 users in an hour for each authenticated user (maximum 15 API call in an hour, 100 users per API call). If you would like to retrieve more than 1,500 followers, first use this function, then convert it with `[[Twbot.user_details|Twbot2.rb references (utilities)]]` when needed.

## Twbot#get_friends(auth = auth_http())

The same as `Twbot#get_followers` except for retrieving the users the authenticated user follows.

## Twbot#get_friends_ids(auth = auth_http())

The same as `Twbot#get_followers_ids` except for retrieving the users the authenticated user follows.

## Twbot#follow_by_screen_name(target_user, auth = auth_http())

Let the authenticated user `auth` follow the `target_user`. `target_user` should be a screen name.

## Twbot#follow_by_user_id(target_user, auth = auth_http())

Let the authenticated user `auth` follow the `target_user`. `target_user` should be a numeric user ID.

## Twbot#follow_by_screen_name(target_user, auth = auth_http())

Let the authenticated user `auth` unfollow the `target_user`. `target_user` should be a screen name.

## Twbot#follow_by_user_id(target_user, auth = auth_http())

Let the authenticated user `auth` unfollow the `target_user`. `target_user` should be a numeric user ID.

## Twbot#following_status(target_user, auth = auth_http())

Retrieves whether the authenticated user follows/is followed by another user `target_user`.

The result has the following format.

    {:following => boolean_auth_user_follows_target_user,
     :followed => boolean_auth_user_is_followed_by_target_user}
