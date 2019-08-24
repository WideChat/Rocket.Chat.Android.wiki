![Google Summer of Code Repo](https://camo.githubusercontent.com/ed508e9c66d718f76333215a139af24f8bb8fa8d/68747470733a2f2f6d75736573636f72652e6f72672f73697465732f6d75736573636f72652e6f72672f66696c65732f4361707475726525323064253237652543432538316372616e253230323031362d30332d303125323030392e34382e31315f302e706e67)

# Project: Improving User Experience with Bots in Android App
- **Student**: Upendra Reddy
- **Github**: [@Upendra Reddy](https://github.com/Cool-fire) 
- **Organisation**: [Rocket.Chat](https://rocket.chat/)
- **Mentor**: [Eric Rosenthal](https://github.com/ear-dev), [James Hepburn](https://github.com/jaytat0)

## Project Goal:
*The Goal of this project is to enhance the user experience with bots by implementing other rich messages types like button element, overflow menu, Date picker, Image element into the existing Rocket chat Android Client. and improving interactivity with bots by adding the API to send the response object to the Rocket.Chat Server*

**GSoC Project link**:https://summerofcode.withgoogle.com/projects/#5175597955809280

# Documents
* [GSOC Proposal with milestones](https://docs.google.com/document/d/1ymFG1LbljYuBO9axL7oFP5EhYxyZr5sDpZKb3NHNX5A/edit?usp=sharing)
* [Design Document for Response Object Implementation](https://docs.google.com/document/d/19oTmDt0YjtDcMDJrSrysdfJ1avhmfpN0u0WdXXx5Ddc/edit?usp=sharing)
* [Design Document for Blocks Implementation](https://docs.google.com/document/d/1ao7ZtO9fMMO3N-aRfHEaY5W5gm09hgcEaSXmLDBe_e0/edit?usp=sharing)

# Demo
* [Demo for Blocks and Response Object in android Client](https://www.youtube.com/watch?v=Q8g1Wq2m8cc)
* [Updating a rich message in Rocket.chat](https://www.youtube.com/watch?v=jRwsyT5IDSc)
* [Overflow menu using blocks in Android Client](https://www.youtube.com/watch?v=zaoM7DtONz8)
* [Datepicker Element using blocks in Android Client](https://www.youtube.com/watch?v=1U18zAyda7w)
* [Install Bots through App](https://www.youtube.com/watch?v=svc22xGE370&t=27s)
* [Install Bots through Slash Command](https://www.youtube.com/watch?v=svc22xGE370&t=27s)
* [Install Bots through Manifest File using Apps](https://www.youtube.com/watch?v=ogkpoeqjFJ0&feature=youtu.be)
* [Install Single Bot through Manifest File](https://www.youtube.com/watch?v=Xrr2XlsZ3TY&feature=youtu.be)

# Contributions
* Issues [Link](https://github.com/WideChat/Rocket.Chat.Android/issues?utf8=%E2%9C%93&q=is%3Aissue+project%3AWideChat%2FRocket.Chat.Android%2F8)
* Commits [Link](https://github.com/Cool-fire/Rocket.Chat.Android/commits/gsoc-blocks-support)

## Pull Requests
### Rocket.Chat
* [Sending Response Object through webhookurl](https://github.com/Cool-fire/Rocket.Chat/pull/1)
* [Implementation of the User create Interface in Apps.engine](https://github.com/RocketChat/Rocket.Chat/pull/15209)
### Rocket.Chat.Android Repo
* [Tall, Compact, Full webviews in Android client](https://github.com/RocketChat/Rocket.Chat.Android/pull/2327)
* [Insert Action Entity To Room Database](https://github.com/RocketChat/Rocket.Chat.Android/pull/2421)
* ### [Blocks Support in Android client](https://github.com/Cool-fire/Rocket.Chat.Android/pull/1/)
  * [Implementation of Section and Action Block](https://github.com/Cool-fire/Rocket.Chat.Android/pull/1/commits/4119a8c6c7588ce61e2336a115be9a16211850f4)
  * [Implementation of Button Element](https://github.com/Cool-fire/Rocket.Chat.Android/pull/1/commits/1011e04fc7ddd13754df12a92fbff62409695e05)
  * [Implementation of Overflow and Datepicker Element](https://github.com/Cool-fire/Rocket.Chat.Android/pull/1/commits/100c7b6126e112f24a0ecaecf74e09b0b4f0f4f7)
  * [Implementation of Image Element](https://github.com/Cool-fire/Rocket.Chat.Android/pull/1/commits/eb75c04c9129a81604d3b6d1394419f5290d6354)

### Rocket.Chat.Kotlin SDK Repo
* [SDK support for blocks in android client](https://github.com/Cool-fire/Rocket.Chat.Kotlin.SDK/pull/1)

### Rocket.chat Apps.Engine
* [Implementation of creating users through App.engine](https://github.com/RocketChat/Rocket.Chat.Apps-engine/pull/133)

## New Repos
* [Rocket.Chat App to test the installation through Apps.Engine](https://github.com/Cool-fire/RocketChat-Bot-App)
* [Repo for Bbot to test the Blocks support in Android client](https://github.com/Cool-fire/bbot-blocks-testbot)

## Glitch
* [Rich message Test Bot](https://glitch.com/~rocketbbot)

### Scope of Future Developments to the project
*All the milestones specified in the proposal are achieved and with this work rocket.chat can support Blocks like section and action Block and also supports the Block elements like Image, overflow, Datepicker, Button elements. Potential future improvements include server side schema validation for blocks json. And also current implementation lacks the context block and divider and can be easily implemented as all the block elements are completed.* 
