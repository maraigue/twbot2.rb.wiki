## twbot2.rbについて

**twbot2.rb**は、OAuthのトークン管理機能と統合された、Twitterのbotを作成するためのフレームワークです。TwitterのAPIを利用するには、OAuthの取り扱い、特にトークンの取得が面倒であるため、それをCUIから実行できるようにするとともに、## twbot2.rbについて

**twbot2.rb**は、OAuthのトークン管理機能と統合された、Twitterのbotを作成するためのフレームワークです。TwitterのAPIを利用するには、OAuthの取り扱い、特にトークンの取得が面倒であるため、それをCUIから実行できるようにするとともに、取得したトークンを用いてTwitterのAPIを利用するためのクラスを自動的に生成するようにしています。

バージョン0.21より、twbot2.rbを単にOAuthのトークン管理のために利用する、すなわちTwitterのbot以外のTwitter用プログラムとしても利用しやすいよう作り直しました。

## 例

botにツイートさせたい内容を、以下に示す形で記述します。

    $ cat greeting_bot.rb
    
    require "./twbot2"
    TwBot.create("config-file.yml", "log-file.log").cui_menu do
      # Define what the bot tweets here
      tweet_list = ["Good morning", "Good afternoon", "Good evening"]
      [tweet_list[rand(tweet_list.size)]] # return as an array
    end

このプログラムを "load" パラメータで呼び出すことで、ツイートされる内容を設定ファイルに追加します。

    $ ruby greeting_bot.rb load
    
    Running mode 'load'...
    [2000-00-00 00:00:00 +0000]
    [cui_menu:mode=load]

"load" パラメータにより設定ファイルに追加された内容を実際にツイートするには、このプログラムを "post" パラメータで呼び出します。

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

ただしこれは失敗します。というのも、ユーザが設定ファイルに登録されていないためです。そこで、設定ファイルにデフォルトのユーザを追加します。

- "User name >" が表示された際には、Twitterのユーザ名を入力します。
- (1) = ブラウザで、Twitterに入力したユーザ名でログインします。
- (2) = そのブラウザで、表示されたURLにアクセスします。
- (3) = 表示されているアプリケーション名が "twbot2.rb" であることを確認し、"Allow"（許可）をクリックします。
- (4) = 表示されたPIN numberを入力します。キャンセルするには何も入力せずにEnterキーを押します。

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

これが終わったら、もう一度このプログラムを "post" パラメータで呼び出します。Twitterに投稿が行えていれば大丈夫です。

    $ ruby greeting_bot.rb post
    
    Running mode 'post'...
    [Updated!] Good afternoon
    [2000-00-00 00:00:00 +0000]
    [cui_menu:mode=post](A tweet has been posted)

## リファレンス

*   [[Constructors|Twbot2.rb references (constructors and program running)]]
    *   `TwBot.create` - Creates an instance of TwBot
    *   `TwBot.new` - Creates an instance of TwBot and run an action
*   [[Running bot program|Twbot2.rb references (constructors and program running)]]
    *   `TwBot#cui_menu` - Generates a CUI menu for program running
    *   `TwBot#run{ ... }` - Runs the specified block
    *   `TwBot#load_tweet{ ... }` - Runs the specified block returning a list of tweets
    *   `TwBot#post_tweet` - Post a tweet loaded in `TwBot#load_tweet`
*   [[Variables for writing bot definitions|Twbot2.rb references (bot information)]]
    *   `@config` - Contents in the configuration file
    *   `@logmsg` - Log message to be stored in log file
    *   `@list` - List name of tweets
*   [[Methods for writing bot definitions|Twbot2.rb references (bot information)]]
    *   `TwBot#user_registered?` - Examines whether specified user is registered in the configuration file
    *   `TwBot#auth_http` - Retrieves OAuth-authenticated HTTP accessor
    *   `TwBot#get_followers`, `TwBot#get_followers_ids` - Retrieves followers
    *   `TwBot#get_friends`, `TwBot#get_friends_ids` - Retrieves friends
    *   `TwBot#follow_by_screen_name`, `TwBot#follow_by_user_id` - follows a user
    *   `TwBot#unfollow_by_screen_name`, `TwBot#unfollow_by_user_id` - follows a user
    *   `TwBot#following_status` - Retrieves whether the authenticated user follows/is followed by another user
*   [[Utilities|Twbot2.rb references (utilities)]]
    *   `TwBot.set_consumer` - Set a consumer token
    *   `TwBot.remove_reply` - Removes replying format from a text ("Hi, @h_hiro_" -> "Hi, @ h_hiro_")
    *   `TwBot.user_details` - Retrieves detailed user information from a list of user IDs
    *   `TwBot.truncate_to_length` - Truncates the end of the string if it is longer than specified length
取得したトークンを用いてTwitterのAPIを利用するためのクラスを自動的に生成するようにしています。

バージョン0.21より、twbot2.rbを単にOAuthのトークン管理のために利用する、すなわちTwitterのbot以外のTwitter用プログラムとしても利用しやすいよう作り直しました。

## 例

botにツイートさせたい内容を、以下に示す形で記述します。

    $ cat greeting_bot.rb
    
    require "./twbot2"
    TwBot.create("config-file.yml", "log-file.log").cui_menu do
      # Define what the bot tweets here
      tweet_list = ["Good morning", "Good afternoon", "Good evening"]
      [tweet_list[rand(tweet_list.size)]] # return as an array
    end

このプログラムを "load" パラメータで呼び出すことで、ツイートされる内容を設定ファイルに追加します。

    $ ruby greeting_bot.rb load
    
    Running mode 'load'...
    [2000-00-00 00:00:00 +0000]
    [cui_menu:mode=load]

"load" パラメータにより設定ファイルに追加された内容を実際にツイートするには、このプログラムを "post" パラメータで呼び出します。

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

ただしこれは失敗します。というのも、ユーザが設定ファイルに登録されていないためです。そこで、設定ファイルにデフォルトのユーザを追加します。

- "User name >" が表示された際には、Twitterのユーザ名を入力します。
- (1) = ブラウザで、Twitterに入力したユーザ名でログインします。
- (2) = そのブラウザで、表示されたURLにアクセスします。
- (3) = 表示されているアプリケーション名が "twbot2.rb" であることを確認し、"Allow"（許可）をクリックします。
- (4) = 表示されたPIN numberを入力します。キャンセルするには何も入力せずにEnterキーを押します。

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

これが終わったら、もう一度このプログラムを "post" パラメータで呼び出します。Twitterに投稿が行えていれば大丈夫です。

    $ ruby greeting_bot.rb post
    
    Running mode 'post'...
    [Updated!] Good afternoon
    [2000-00-00 00:00:00 +0000]
    [cui_menu:mode=post](A tweet has been posted)

## リファレンス

*   [[Constructors|Twbot2.rb references (constructors and program running)]]
    *   `TwBot.create` - Creates an instance of TwBot
    *   `TwBot.new` - Creates an instance of TwBot and run an action
*   [[Running bot program|Twbot2.rb references (constructors and program running)]]
    *   `TwBot#cui_menu` - Generates a CUI menu for program running
    *   `TwBot#run{ ... }` - Runs the specified block
    *   `TwBot#load_tweet{ ... }` - Runs the specified block returning a list of tweets
    *   `TwBot#post_tweet` - Post a tweet loaded in `TwBot#load_tweet`
*   [[Variables for writing bot definitions|Twbot2.rb references (bot information)]]
    *   `@config` - Contents in the configuration file
    *   `@logmsg` - Log message to be stored in log file
    *   `@list` - List name of tweets
*   [[Methods for writing bot definitions|Twbot2.rb references (bot information)]]
    *   `TwBot#user_registered?` - Examines whether specified user is registered in the configuration file
    *   `TwBot#auth_http` - Retrieves OAuth-authenticated HTTP accessor
    *   `TwBot#get_followers`, `TwBot#get_followers_ids` - Retrieves followers
    *   `TwBot#get_friends`, `TwBot#get_friends_ids` - Retrieves friends
    *   `TwBot#follow_by_screen_name`, `TwBot#follow_by_user_id` - follows a user
    *   `TwBot#unfollow_by_screen_name`, `TwBot#unfollow_by_user_id` - follows a user
    *   `TwBot#following_status` - Retrieves whether the authenticated user follows/is followed by another user
*   [[Utilities|Twbot2.rb references (utilities)]]
    *   `TwBot.set_consumer` - Set a consumer token
    *   `TwBot.remove_reply` - Removes replying format from a text ("Hi, @h_hiro_" -> "Hi, @ h_hiro_")
    *   `TwBot.user_details` - Retrieves detailed user information from a list of user IDs
    *   `TwBot.truncate_to_length` - Truncates the end of the string if it is longer than specified length
