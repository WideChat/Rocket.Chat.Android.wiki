A survey of rich message types across popular chat platforms -- sometimes referred to as channels in the chatbot context -- to get a sense of what is implemented and how they overlap. This also attempts to give names for each category or type of rich message piece with select screenshots to aid in deciding what should be added to Rocket.chat.

Note: "Attachments" below are referred to as "cards" in the documentation of many platforms.

| Rich Message Feature | Messenger | Telegram | Kik | Slack | Viber |  
| :--- | :---: | :---: | :---: | :---: | :---: |
| [Basic Attachments](#basic_attachments)|x|x|x|x|x|
| [Attachments Including Buttons](#attachments_including_buttons)|x|x|x|x|x|
| [Buttons](#buttons)|x|x|x|x|x|
| [Special Buttons](#special_buttons)|x|x|x| | |
| [List Template](#list_template)|x| | | | |
| [Carousel](#carousel)|x| | | |x|
| [Menu Above/Below Composer](#composer_menu)|x|x|x|x|x|
| [Integrated Webviews](#integrated_webviews)|x| | | | |
| [Dropdown Menu](#dropdown_menu)| | | |x| |

<a name="basic_attachments"></a>
## Basic Attachments 

This is the simplest form of rich message. It has no buttons that allow a user to send a message back in the chat but it does provide a hyperlink so the user can click and open up some web page.

## Attachments Including Buttons <a name="attachments_including_buttons"></a>

This is an image with a button or buttons associated with it and when the button is clicked it performs an action.

<a name="buttons"></a>
## Buttons 

These are clickable words possibly with styling and an image/icon associated with it. 

Currently Rocket.chat has [command words](https://github.com/PropertyUX/rocketchat-commandwords) that operates similarly in a rudimentary way.

### Actions Upon Button Click

So far we've seen four types of actions that occur on click of buttons:

1. send a message into the chat window
2. send a message back to the bot but do not display it in the chat window
3. open up a new web page via a url
4. a configurably sizable webview in front of the chat window

### Button Examples

Buttons in chatbots have a wide range of styles and placements. Besides these examples of horizontal and vertically aligned buttons, there is also variation in where buttons appear in relation to the composer. Bots in Telegram, Kick, and Viber seem to be making extensive use of buttons below the composer. See [Menu Above/Below Composer](#composer_menu) for examples.  

#### Horizontal Buttons

Below are a couple horizontal buttons in Slack followed by other examples from Messenger's [Quick Replies](https://developers.facebook.com/docs/messenger-platform/send-messages/quick-replies).

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/slack_link_button.png]]

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/messenger_quick_reply.png]]

#### Vertical Buttons

The following are two examples of buttons listed vertically at the bottom of attachments/cards in Telegram and Messenger. 

 [[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/telegram_url_button.png]]  [[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/messenger_url_button.png]]

Messenger's general button template uses vertical buttons. Attaching up to three of these is supported in Messenger, but other platforms don't seem to have that limitation on the number of vertically listed buttons:

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/messenger_general_button.png]]

<a name="special_buttons"></a>
### Special Buttons 

Messenger has a number of similarly-formed pre-defined [message templates](https://developers.facebook.com/docs/messenger-platform/send-messages/buttons) for actions like Buy, Share, Call, Play Game, etc that then go to built-in follow-on actions like a checkout dialog in the case of Buy.

Telegram has a couple of these that it calls [special buttons](https://core.telegram.org/bots/2-0-intro#locations-and-numbers). Theirs request the user's phone number and/or location.

One of Kik's Suggested Response button options is something called [Friend Picker](https://dev.kik.com/#/docs/messaging#friend-picker-response-object) that can be used to invite friends to a bot.

### Quick Reply/Suggested Response Buttons

Messenger has [Quick Reply](https://developers.facebook.com/docs/messenger-platform/send-messages/quick-replies) buttons that appear prominently above the composer. These have a title and an optional image. Upon click the button(s) is dismissed and a message is sent to the conversation. 

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/messenger_quick_reply.png]]

Kik has its own version of Quick Reply that it calls Suggested Responses. These appear below the composer and look like menu items:

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/kik_suggested_response.png]] 

<a name="list_template"></a>
## List Template 

Multiple attachments vertically displayed. The Microsoft Bot Framework docs refer to this as list layout. When non-carousel (see below) this appears to be standard across platforms. Here is list layout of some articles in Telegram and Slack:

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/telegram_list_layout.png]]   [[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/slack_list_layout.png]]

Messenger calls its version of this [list template](https://developers.facebook.com/docs/messenger-platform/send-messages/template/list) with a few different layout options. 

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/messenger_list_template.png]]

<a name="carousel"></a>
## Carousel 

An array of attachments/cards can be displayed left to right with a slider -- [Facebook recommends](https://developers.facebook.com/docs/messenger-platform/send-messages/template/generic) using this only when you think the first one is very likely to be desired and the ones to the right are just possible/recommendations of things the user might be interested in. Messenger supports up to ten templates/cards/attachments in a carousel.

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/messenger_carousel_with_cards.png]]

Below is another example of a carousel in Messenger with an attachment with buttons in list layout immediately below it:

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/messenger_carousel_with_vertical.png]]

Note: the documentation of some platforms calls vertical displays of attachments/cards also a "carousel". This is called simply "list layout" in other places. We're probably better off reserving the term carousel for only the horizontal display with slider to avoid confusion.

<a name="composer_menu"></a>
## Menu Above/Below Composer 

Menu choices above or below the composer box. In Messenger this is referred to as a Persistent Menu.

In Kik and Messenger the menu is below the composer (Note: Metagon doesn't exist for Messenger so it has a different menu example than the others in the screenshot. But all Messenger ones follow this same pattern - a couple menu items and then "More" to others):

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/kik_below_composer_menu.png]] 
 [[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/messenger_below_composer_menu.png]] 


In Slack and Telegram the menu appears above the composer for Metagon:


 [[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/slack_below_composer_menu.png]] 
 [[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/telegram_below_composer_menu.png]]


In Telegram and others the menu placement depends on the bot it seems. For Swelly it's below the composer (note the icons in the buttons in this case):

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/telegram_above_composer_menu.png]]

As [this](https://www.viber.com/blog/2017-06-12/best-viber-chatbots-you-should-already-be-following/) shows,
Viber chatbots are also extensively using the real estate below the composer for buttons, menus, and images.


<a name="integrated_webviews"></a>
## Integrated Webviews 

The pages displayed in [Messenger webviews](https://developers.facebook.com/docs/messenger-platform/webview) can include a javascript SDK file, which allows the webview to access platform components/context like user profile, payments, what bot you are talking to, etc.

<TODO: get a clearer version of below>

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/messenger_integrated_webview.png]]

Thus far Messenger is the only chat with this webview functionality that we've seen. 

<a name="dropdown_menu"></a>
## Dropdown Menu 

Slack has a feature called [Message Menus](https://api.slack.com/docs/message-menus) which supports a dropdown that can be populated with predetermined actions/choices, a list of members, a list of workspaces, etc.

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/slack_message_menu.png]]

<TODO: should stickers be added to this? (Telegram at the least: https://core.telegram.org/bots/2-0-intro#new-types-of-content)>
<TODO: mention Kik's message types structure somewhere: https://dev.kik.com/#/docs/messaging#message-formats>
<TODO: add where slash command menus are supported?> 

## Resources and Further Notes

### Channel Inspector

Microsoft's Bot Framework site has a [Channel Inspector](https://docs.botframework.com/en-us/channel-inspector/channels/Slack?f=Carousel&e=example1) in which you can see what different bot features -- carousel, buttons, etc -- look like in different platforms.

### botlist.co

[https://botlist.co/](https://botlist.co/) has a searchable list of thousands of bots. The results list the platforms in which that bot is supported. This is useful for somewhat apples-to-apples comparisons of a given bot across platforms. You can also filter the search to only give bots supported in a desired platform (filter for Kik bots for example).

### Viber/Messenger/Telegram Element Comparison

A [survey](https://singularika.com/chatbots/interface_elements/) of elements of Viber, Messenger, and Telegram. Includes Audio and Video. Note: this refers to Quick Replies in Telegram. Will update the Quick Reply section above if this is confirmed elsewhere.

### Notes On Slack

[This link](http://grandlogic.blogspot.com/2017/06/the-missing-slack-bot-conversational-ui.html) from last year noting what Slack is lacking in bot support still seems accurate. Namely the following are not yet supported: conversational ui alignment, webview integration, horizontal scrolling carousel, quick replies. 
