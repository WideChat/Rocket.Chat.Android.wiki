A survey of rich message types across popular chat platforms, often referred to as channels in the chatbot context, to get a sense of what is implemented and how they overlap. This also attempts to give names for each category or type of rich message piece -- quick replies versus attachments with buttons, etc. -- with screenshots to aid in deciding what should be added to Rocket.chat.

Note: "Attachments" below are referred to as "cards" in the documentation of many channels

## Basic Attachments

This is the simplest form of "rich message". It has no "buttons" that allow a user to send a message back in the chat but it does provide a hyperlink so the user can click and open up some web page.

## Attachments Including Buttons

This is an image with a button or buttons associated with it and when the button is clicked again it sends a message into the chat window or opens a url.

## Buttons

These are clickable words possibly with styling and an image/icon associated with it. A button can open a web link or send a message into a chat window.

Currently Rocket.chat has command words (https://github.com/PropertyUX/rocketchat-commandwords) that operates similarly in a rudimentary way.

### Actions Upon Button Click

So far we've seen four types of actions that occur on click of buttons:

1. send a message into the chat window
2. send a message back to the bot but do not display it in the chat window
3. open up a new web page via a url
4. a configurably sizable webview in front of the chat window

### Button Examples

Here are some examples of what are called URL or Link buttons depending on the platform that go to a URL. Below is Slack, Telegram, and Messenger.

<TODO: clean these up. Add more?>

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/slack_link_button.png]]  [[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/telegram_url_button.png]]  [[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/messenger_url_button.png]]

Messenger's general button template takes the below form. Attaching up to three of these is supported:

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/messenger_general_button.png]]

Messenger also has a number of similarly-formed pre-defined button types for actions like Buy, Share, Call, Play Game, etc (https://developers.facebook.com/docs/messenger-platform/send-messages/buttons) that then go to built-in follow-on actions like a checkout dialog in the case of Buy.

Telegram also has a couple of these that it calls special buttons. Theirs request the user's phone number and/or location (https://core.telegram.org/bots/2-0-intro#locations-and-numbers).

### Quick Reply/Suggested Response Buttons

Messenger has Quick Reply buttons that appear prominently above the composer. These have a title and an optional image. Upon click the button(s) is dismissed and a message is sent to the conversation  (https://developers.facebook.com/docs/messenger-platform/send-messages/quick-replies). 

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/messenger_quick_reply.png]]

Kik has its own version of Quick Reply that it calls Suggested Responses. These appear below the composer and look like menu items:

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/kik_suggested_response.png]] 

## List Layout (Vertical Display of Multiple Attachments/Cards)

Multiple attachments vertically displayed. The Microsoft Bot Framework docs refer to this as list layout. When non-carousel (see below) this appears to be standard across channels. Here is list layout of some articles in Telegram and Slack:

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/telegram_list_layout.png]]   [[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/slack_list_layout.png]]

Messenger calls its version of this List Template with a few different layout options (https://developers.facebook.com/docs/messenger-platform/send-messages/template/list). 

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/messenger_list_template.png]]

## Carousel

An array of attachments/cards can be displayed left to right -- Facebook recommends using this only when you think the first one is very likely to be desired and the ones to the right are just possible/recommendations of things the user might be interested in (https://developers.facebook.com/docs/messenger-platform/send-messages/template/generic). Messenger supports up to ten templates/cards/attachments in a carousel.

<TODO: change these to landscape view>

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/messenger_carousel_with_cards.png]]

Below is another example of a carousel in Messenger with an attachment with buttons in list layout immediately below it:

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/messenger_carousel_with_vertical.png]]

Note: while documentation indicates horizontal carousel supported in other channels besides Messenger, thus far have not actually found an example in the wild. Will update if/when that changes.

## Menu Above/Below Composer

Menu choices above or below the composer box. In Messenger this is referred to as a Persistent Menu.

In Kik and Messenger the menu is below the composer (Note: Metagon doesn't exist for Messenger so it has a different menu example than the others in the screenshot. But all Messenger ones follow this same pattern - a couple menu items and then "More" to others):

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/kik_below_composer_menu.png]] 
 [[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/messenger_below_composer_menu.png]] 


In Slack and Telegram the menu appears above the composer for Metagon:


 [[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/slack_below_composer_menu.png]] 
 [[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/telegram_below_composer_menu.png]]


In Telegram (and perhaps others) the menu placement depends on the bot it seems. For Swelly it's above the composer (note the icons in the buttons in this case):

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/telegram_above_composer_menu.png]]

## Integrated Webviews

https://developers.facebook.com/docs/messenger-platform/webview

The pages displayed in FB messenger webviews can include a javascript SDK file, which allows the webview to access platform components/context like user profile, payments, what bot you are talking to, etc.

<TODO: get a clearer version of below>

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/messenger_integrated_webview.png]]

Thus far Messenger is the only chat with this webview functionality that we've seen. A sampling of other channel behaviors with links (with chrome as default browser):

* Riot - opens new chrome browser window
* Slack - opens a chrome custom tab in Slack
* Messenger - webview, as noted
* Telegram - opens a chrome custom tab in a new window
* Kik - opens a separate Kik window of as yet undetermined browser type. Has Share/Open in New Browser/Copy Link Address options
* Hipchat - opens new chrome browser window

## Message Menus

Slack has a feature called Message Menus which supports a dropdown that can be populated with predetermined actions/choices, a list of members, a list of workspaces, etc (https://api.slack.com/docs/message-menus).

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/slack_message_menu.png]]

## Conversational UI Alignment

This is probably beyond the scope of rich messaging technically, but seems worth noting when considering layout decisions. Of the platforms surveyed thus far, Slack, Hipchat, and Rocket do not support the conversation being aligned to opposite sides, while the rest do. For example Kik:

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/kik_ui_alignment_cropped.png]]

Whereas Slack et al have all messages in the conversation left-aligned:

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/slack_ui_alignment_cropped.png]]

<TODO: should stickers be added to this? (Telegram at the least: https://core.telegram.org/bots/2-0-intro#new-types-of-content)>
<TODO: mention Kik's message types structure somewhere: https://dev.kik.com/#/docs/messaging#message-formats>
<TODO: add where slash command menus are supported?> 

## Resources and Further Notes

### Channel Inspector

Microsoft's Bot Framework site has a Channel Inspector in which you can see what different bot features -- carousel, buttons, etc -- look like in different channels: https://docs.botframework.com/en-us/channel-inspector/channels/Slack?f=Carousel&e=example1

### botlist.co

https://botlist.co/ has a searchable list of thousands of bots. The results list the channels in which that bot is supported. This is useful for somewhat apples-to-apples comparisons of a given bot across channels. You can also filter the search to only give bots supported in a desired channel (filter for Kik bots for example).

### Viber/Messenger/Telegram Element Comparison

A survey of elements of Viber, Messenger, and Telegram. Includes Audio and Video. Note: this refers to Quick Replies in Telegram. Will update the Quick Reply section above if this is confirmed elsewhere.

https://singularika.com/chatbots/interface_elements/

### Notes On Slack

This link from last year noting what Slack is lacking in bot support still seems accurate: http://grandlogic.blogspot.com/2017/06/the-missing-slack-bot-conversational-ui.html. Namely the following are not yet supported: conversational ui alignment, webview integration, horizontal scrolling carousel, quick replies. 
