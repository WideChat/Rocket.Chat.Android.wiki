This is a proposed implementation of rich message types in Rocket.chat. It's meant as a spec for how to describe in JSON format the initial types we intend to implement in a first round of development. It's also meant to start a discussion with the aim of fine tuning and deciding on the best implementation.

This implementation adds a `payload` field to [the message object described here](https://rocket.chat/docs/developer-guides/realtime-api/the-message-object/)

The payload contains a `type` field:
- `type`: _(Required)_ The type of content encapsulated in the payload. It is used to describe the content and indicate to the client how to layout and display the rich message.

This document will describe several payload types. Using the payload.type method to describe a rich message should be very extensible and lead to many more potential types moving forward.

Types that are described in more detail below include:
- `image`: An image only.
- `horizontal_buttons`: An array of button objects to be displayed horizontally on the screen.
- `vertical_buttons`: An array of button objects to be displayed vertically on the screen.
- `generic_template`: A basic rich message layout that can include any or all of title, text body, image, link and buttons

Example JSON of a simple image only message showing the use of the payload field:
```json
{
    "messages": [
        {
            "_id": "<message-id>",
            "rid": "<room-id>",
            "payload": {
                    "type": "image",
                    "image_url": "<imgage-url>",
                    "image_description": "This is my image!"
            },
            "ts": { "$date": 1480377601 },
            "u": {
                "_id": "<user-id>",
                "username": "<username>"
            },
            "_updatedAt": { "$date":1480377601 },
            "editedAt": { "$date": 1480377601 },
            "editedBy": {
                "_id": "<user-id>",
                "username": "<username>"
            }
        },
    ]
}
```

Below is a list representing the rich message types we intend to implement as a starting point. Our [full survey of rich message types can be found here](https://github.com/WideChat/Rocket.Chat.Android/wiki/A-Survey-of-Rich-Messaging-in-Chatbots)

| Rich Message Feature | 
| :--- |
| [Buttons](#buttons)
| [Generic Template](#basic_rich_message)
| [Rich Messaging Below Composer](#rich_messaging_below_composer)
| [Integrated Webviews](#integrated_webviews)

<a name="buttons"></a>
## Buttons 

These are clickable words or graphics possibly with styling and an image/icon associated with it. Currently Rocket.chat has command words that operates similarly in a rudimentary way. Buttons in chatbots have a wide range of styles and placements. 

Buttons can be added to the payload by using the `buttons` array consisting of one or more button objects. The button object contains these fields:

- `type`: One of these "url", "web_view", or "postback"
- `title`: Button title. (String)
- `url`: _(Required with url type)_ This URL is opened in a mobile browser when the button is tapped.  (String)
- `web_url`: _(Required with web_view type)_ This URL is opened in an integrated webview. The page view is in front of the chat window and it can be a configurably sized in conjunction with the `webview_height_ratio` field.  (String)
- `webview_height_ratio`: _(Optional with web_view type)_ Height of the webview. Valid values: "compact", "tall", "full". Defaults to full.
- `payload`: _(Required with the postback type) This data will be sent back to your webhook. (String)
- `image`: _(Optional)_ Url to an image to be displayed in a button.

### Actions Upon Button Click

So far we've seen four types of actions that occur on click of buttons:

1. Send a message into the chat window _("type": "postback")_
2. Send a message back to the bot but do not display it in the chat window _("type": "postback")_
3. Open up a new web page via a url _("type": "url")_
4. A configurably sizable webview in front of the chat window. _("type": "web_view")_ See [Integrated Webview](#integrated_webviews) below.



### Horizontal Buttons

Below are a couple horizontal buttons in Slack followed by other examples from Messenger's [Quick Replies](https://developers.facebook.com/docs/messenger-platform/send-messages/quick-replies).

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/slack_link_button.png]]

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/messenger_quick_reply.png]]

A horizontal button layout can be described to the client by using `horizontal_buttons` in the payload.type field.

Example JSON using horizontal buttons.
```json
"payload":{
                "type":"horizontal_buttons",
                "text":"What do you want to do next?",
                "buttons":[
                    {
                        "type":"web_url",
                        "title":"<button-text>",
                        "web_url": "<url-to-open-in-integrated-webview>",
                        "webview_height_ratio": "<compact | tall | full>",
                    },
                    {
                        "type":"postback",
                        "title":"<button-text>",
                        "payload": "<developer-defined-payload>",
                    },
                    {
                        "type":"url",
                        "title":"<button-text>",
                        "url": "<url-to-open-in-mobile-browser>",
                        "image": "<url-to-image-displayed-in-button>"
                    },       
                ]
            },
```

### Vertical Buttons

Here's an example from Telegram of buttons listed vertically. 

 [[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/telegram_below_composer_menu.png]]

A vertical button layout can be described to the client by using `vertical_buttons` in the payload.type field. 
```json
"payload":{
                "type":"vertical_buttons",
                "text":"What do you want to do next?",
                "buttons":[
                    {
                        "type":"web_url",
                        "title":"<button-text>",
                        "web_url": "<url-to-open-in-integrated-webview>",
                        "webview_height_ratio": "<compact | tall | full>",
                    },
                    {
                        "type":"postback",
                        "title":"<button-text>",
                        "payload": "<developer-defined-payload>",
                    },
                    {
                        "type":"url",
                        "title":"<button-text>",
                        "url": "<url-to-open-in-mobile-browser>",
                        "image": "<url-to-image-displayed-in-button>"
                    },       
                ]
            },
```


<a name="basic_rich_message"></a>
## Generic Template

This is our basic form of rich message designed to combine various native message types. It can include buttons that allow a user to send a message back in the chat, it can have an image and provides a hyperlink so the user can click and open up some web page. It generally consists of a title, text body, image, link and possibly buttons, or any combination of types. _(It is variously referred to as card or slide or attachment. We've chosen to stay away from attachment below in order to distinguish it from a file that a user may upload into a chat window.)_

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/slack_attachment_with_buttons1.png]]

The Generic Template contains these fields:

- `template_type`: must be "generic" (String)
- `elements`: An array of element objects that describe instances of the generic template to be sent.

The Elements array contains these fields:

- `title`: The title to display in the template. (String)
- `subtitle`: _(Optional)_  The subtitle to display in the template. (String)
- `image_url`: _(Optional)_ The URL of the image to display in the template. (String)
- `default_actions`: _(Optional)_ The default action executed when the template is tapped. Accepts the same properties as URL button, except title. (Object)
- `buttons`: _(Optional)_ An array of buttons to append to the template. A maximum of 3 buttons per element is supported.

```json
"payload": {
  "type":"generic_template",
  "elements":[
     {
      "title":"<TITLE_TEXT>",
      "image_url":"<IMAGE_URL_TO_DISPLAY>",
      "subtitle":"<SUBTITLE_TEXT>",
      "default_action": {
        "type": "web_url",
        "url": "<DEFAULT_URL_TO_OPEN>",
        "webview_height_ratio": "<COMPACT | TALL | FULL>"
      },
      "buttons":["<BUTTON_OBJECT>", "<BUTTON_OBJECT>", "<BUTTON_OBJECT>" ]      
    },
  ]
}
```

While Viber, Kik, and Telegram also support Embedded List messages their emphasis seems to be more on using Custom Keyboards for things like buttons, images, etc. See [Custom Keyboards](https://github.com/WideChat/Rocket.Chat.Android/wiki/A-Survey-of-Rich-Messaging-in-Chatbots#custom-keyboards) below.




<a name="rich_messaging_below_composer"></a>
## Rich Messaging Below Composer 

Of the surveyed platforms, only Slack doesn't appear to support bot content below the composer.

### Custom Keyboards

Kik, Telegram, and Viber have a feature called custom keyboards which is a special keyboard with predefined reply options or actions. Here are a couple examples from Telegram and Viber:

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/telegram_above_composer_menu.png]]  [[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/viber_below_composer.png]]

### Persistent Menu

Messenger by contrast supports what it calls a [Persistent Menu](https://developers.facebook.com/docs/messenger-platform/send-messages/persistent-menu) below the composer. An always-on menu, it follows the below pattern of a couple menu items and then "More" with an arrow to others):

 [[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/messenger_below_composer_menu.png]] 

<a name="integrated_webviews"></a>
## Integrated Webviews 

The pages displayed in [Messenger webviews](https://developers.facebook.com/docs/messenger-platform/webview) can include a javascript SDK file, which allows the webview to access platform components/context like user profile, payments, what bot you are talking to, etc. The height of the webview when it opens is configurable:

[[https://github.com/WideChat/Rocket.Chat.Android/blob/jh-rich-message-wiki/messenger_integrated_webview_sizes.png]]

Thus far Messenger is the only chat with this webview functionality that we've seen.

## Resources and Further Notes

### Message Specifications

[Kik](https://dev.kik.com/#/docs/messaging)<br/>
[Messenger](https://developers.facebook.com/docs/messenger-platform/send-messages)<br/>
[Slack](https://api.slack.com/docs/messages)<br/>
[Telegram](https://core.telegram.org/bots/api)<br/>
[Viber](https://developers.viber.com/docs/api/rest-bot-api/)<br/>

### Channel Inspector

Microsoft's Bot Framework site has a [Channel Inspector](https://docs.botframework.com/en-us/channel-inspector/channels/Slack?f=Carousel&e=example1) in which you can see what different bot features -- carousel, buttons, etc -- look like in different platforms.

### Bot List Sites

[https://chatbottle.co/](https://chatbottle.co/) and [https://botlist.co/](https://botlist.co/) have a searchable list of thousands of bots. The results list the platforms in which that bot is supported. This is useful for somewhat apples-to-apples comparisons of a given bot across platforms. You can also filter the search to only give bots supported in a desired platform (filter for Kik bots for example).

### Viber/Messenger/Telegram Element Comparison

A [survey](https://singularika.com/chatbots/interface_elements/) of elements of Viber, Messenger, and Telegram. Includes Audio and Video. 

### Notes On Slack

[This link](http://grandlogic.blogspot.com/2017/06/the-missing-slack-bot-conversational-ui.html) from last year noting what Slack is lacking in bot support still seems accurate. Namely the following are not yet supported: conversational ui alignment, webview integration, horizontal scrolling carousel, quick replies. 
