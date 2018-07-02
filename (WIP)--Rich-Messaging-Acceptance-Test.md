These will be tested by sending messages to RichMessageTestBot at https://dev.veranda.viasat.io/direct/RichMessageTestBot, which should then send the described attachments based on configuration of intents in dialogflow. 

RichMessageTestBot is also configured as an app in Slack for testing purposes here: https://webfootnotes.slack.com/messages/DBBUCQ355/. (A general example of an attachment with buttons can be triggered by "slack attachment with buttons" message.) 

### 1. Text Button With Url

1. User sends “text button with url”
1. Bot returns a button with text in it
1. User clicks the button
1. A chrome custom tab of a url opens

The custom payload in dialogflow:

```json
{
  "attachments": [
    {
      "title": "text button with url",
      "actions": [
        {
          "type": "button",
          "text": "Book flights",
          "url": "http://www.kayak.com",
          "url_view_type": "chrome_custom_tab"
        }
      ]
    }
  ]
}
```

Sending "slack text button with url" message to the richmessagetestbot in slack produces the slack equivalent of this button for reference.

### 2. Text Button With Msg in Chat Window

1. User sends “text button with msg in chat window”
1. Bot returns a button with text in it
1. User clicks the button
1. Some text goes to that chatroom as being from the user ("hello in the chat window")
1. Bot sends a response to that text in the window

### 3. Image Button With Url

1. User sends “image button with url”
1. Bot returns a button with an image in it
1. User clicks the button
1. A chrome custom tab of a url opens

### 4. Image Button With Msg in Chat Window

1. User sends “image button with msg in chat window”
1. Bot returns a button with an image in it
1. User clicks the button
1. Some text goes to that chatroom as being from the user ("I clicked the airplane")
1. Bot sends a response to that text in the window

### 5. Attachment With Multiple Buttons

1. User sends "multiple buttons"
2. Bot returns multiple buttons (vertically for now presumably as that is the slack way on mobile)

### 6. Button With Msg Not Displayed in Window 

1. User sends “button with msg not in chat window”
1. Bot returns a button
1. User clicks the button ("msg not in chat window sent" sent to bot)
1. Bot sends a response back into the chat room confirming that the button click sent to the bot ("msg not in chat window received")


### 7. Url Button With Webview (add field to distinguish)

1. User sends “button with webview”
1. Bot returns a button
1. User clicks the button 
1. A webview of a url opens ("

### 8. configuration of webview size (add field to specify size)

