## Response Object Design and Implementation

**Abstract:** The aim of this document is to design a response object for introducing interactivity in rich messages in Rocket.chat and exploring the ways to send the response object to bot. This document also summarizes on how the slack and telegram sends the messages back and forth between bot and room.

**Interactive Message Flow:**

The present rich messages implementations are static and doesn’t support any continuous interactions with the bot. But continuous interactivity with bot is required for better conversations.
 
1. **Origin:** The origin for an interactive message would be the user makes a request for the interactive rich message component and the rich message is sent to the user by the bot.
2. **Interaction:** The rich message may be static component i.e doesn’t start a new flow or it is interactive i.e starts a flow of messages by sending message back to bot. The interaction happens when user acts upon on the interactive component like clicking a button or selecting an item from the menu.
3. **Request:** When the interaction happens a response payload corresponding to the interacted component is sent to the bot from the Rocket chat API and the response payload contains details about the room, user, original message … etc
4. **Respond Back:** After receiving the response payload it’s upto the bot on how to handle the response i.e based upon the response, the bot may start a call to external services and update in the room by sending a new interactive message or stop the conversation just by acknowledging with ok response back to the room.



