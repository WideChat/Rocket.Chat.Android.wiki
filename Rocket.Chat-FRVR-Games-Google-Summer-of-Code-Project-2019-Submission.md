# Project : FRVR Games
## Student: Shiqi Mei (@lolimay)
- [LinkedIn](https://www.linkedin.com/in/shiqi-mei-121a26191/)
- [GitHub](https://github.com/lolimay)
- [Email](lolimay@lolimay.cn)
## Mentors: [Peter Lepeska](https://github.com/bizzbyster), [Douglas Gubert](https://github.com/d-gubert), [Sing Li](https://github.com/Sing-Li), [Karan Bedi](https://github.com/kb0304)
![](https://camo.githubusercontent.com/2be6849d08b5f17f86ff2b91ee7cd138565f8c2d/68747470733a2f2f312e62702e626c6f6773706f742e636f6d2f2d542d6a45634b63334549632f584a5658556c6457454a492f41414141414141414234552f4d716b312d585051304c4575656d413136535855513467626558776a6944464477434c63424741732f73313630302f47536f432532422d253242566572746963616c253242576964652532422d25324247726179253242546578742532422d253242576869746525324242472e706e67)

The goal of this project is to enhance Rocket.Chat apps.engine to make RocketChat support chat-based games.

## Documents
1. [Game Center:  Adding Interactive UI Games to Rocket.Chat Apps](https://docs.google.com/document/d/1uZqsbGpVtjyMoT-bF7MfYx5aJtmCzNeleCNb2gwC-Tk/edit#heading=h.e2g8img74vvt)
2. [The introduction for the rcEmbeddedSdk architecture](https://docs.google.com/document/d/1GHjFRk3EMbtQGVIsM6VW7bCrHaAqbt_IQlCxCyh1RYY/edit)
3. [Integrating Chat-Based Games](https://docs.google.com/document/d/1l8_iad7EN8sHz6JiWC0SJMyrLzstJO-9E2KIHKbAMtw/edit#heading=h.2gazcsgmxkub)

## Demo
1. [\[FRVR\] externalComponent Implementation](https://s3.amazonaws.com/uploads.use1.cloud.rocket.chat/eoRXMCHBbQCdDnrke/uploads/iXiA6d2H43iemzEJo/WAZSBAxoyXkLv8NPr/EY8bjjWeesNkxo2HA?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAILPK6SHTK5RJZLHQ%2F20190821%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20190821T102719Z&X-Amz-Expires=120&X-Amz-Signature=e200a5bad90b5653c360dbb6616ae320931a875ddea7e4deedc01c922f3982f2&X-Amz-SignedHeaders=host&response-content-disposition=inline%3B%20filename%3D%22external_component.mp4%22)
1. [\[FRVR\] Rocket.Chat Game Invitation](https://drive.google.com/file/d/1Sqm3L4xE7um4BpUR8ikGpmeKixQyamh-/view?usp=sharing)
2. [\[FRVR\] Rocket.Chat AppEmbeddedSDK & WebHooks](https://s3.amazonaws.com/uploads.use1.cloud.rocket.chat/eoRXMCHBbQCdDnrke/uploads/iXiA6d2H43iemzEJo/WAZSBAxoyXkLv8NPr/CwWCjzabssh85fqFf?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAILPK6SHTK5RJZLHQ%2F20190821%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20190821T102422Z&X-Amz-Expires=120&X-Amz-Signature=15c3c1afc9c9089bd6b8305403e7323bcda09f1b02bea52bafd572505152bcc3&X-Amz-SignedHeaders=host&response-content-disposition=inline%3B%20filename%3D%22AppEmbeddedSDK%26WebHooks_demo.mp4%22)
3. [\[FRVR\] Single Player Mode Basketball in Rocket.Chat](https://s3.amazonaws.com/uploads.use1.cloud.rocket.chat/eoRXMCHBbQCdDnrke/uploads/iXiA6d2H43iemzEJo/WAZSBAxoyXkLv8NPr/bWswWYRZ5wqu4ZEQS?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAILPK6SHTK5RJZLHQ%2F20190821%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20190821T102533Z&X-Amz-Expires=120&X-Amz-Signature=6333184b4e8273e5abb6b9c9a6988e51d6f1ae16564984eb7620cbcd92f6c2bf&X-Amz-SignedHeaders=host&response-content-disposition=inline%3B%20filename%3D%22frvr_basketball_in_RocketChat.mp4%22)
1. [\[Koji\] Button War Game Demostration](https://drive.google.com/file/d/1HMi9WHxP2KJKMDz-0vtAd-dv7s6ieIxg/view?usp=sharing)
6. [Live Demo](https://frvrexperimental.rocket.chat)

## Contributions
1. [Merged Pull Requests](https://github.com/pulls?q=is:pr+org:RocketChat+author:lolimay+is:merged)
2. [Issues](https://github.com/issues?q=is:issue+org:RocketChat+author:lolimay)
2. [Opened Pull Requests](https://github.com/pulls?q=is:pr+org:RocketChat+author:lolimay+is:open)
3. New Repos
    - [Rocket.Chat.Game-SDK-Demo](https://github.com/lolimay/Rocket.Chat.Game-SDK-Demo)
    - [rcEmbeddedSdk](https://github.com/lolimay/rcEmbeddedSdk)
    - [Button-War-rocketchat-demo](https://github.com/lolimay/Button-War-rocketchat-demo)

## Rocket.Chat Games Foundation (FRVR Games Support)
### Part 1 externalComponent
The main changes are listed below:
1. [**The Work in Apps.engine Repo**](https://github.com/RocketChat/Rocket.Chat.Apps-engine/pull/131)
    - [Implement the interface IExternalComponentsExtend](https://github.com/RocketChat/Rocket.Chat.Apps-engine/pull/131/commits/be51ecad053cbc0e739f021e5db4f10e97374c93)
    - [Implement AppExternalComponentManager](https://github.com/RocketChat/Rocket.Chat.Apps-engine/pull/131/commits/b7fc06e83c3f65e923b2ca0e18252bd565460934)
2. [**The Work in Rocket.Chat Repo**](https://github.com/RocketChat/Rocket.Chat/pull/15111)
    - [Implement Game Center](https://github.com/RocketChat/Rocket.Chat/pull/15111/commits/73f57faf78c91780042620e04fce144853078c95)
    - [Add new rest api apps/games](https://github.com/RocketChat/Rocket.Chat/pull/15111/commits/a48444f3c9e9429877b37538079d80b720f2dc00)
    - [Add gameModal for game's presentaion](https://github.com/RocketChat/Rocket.Chat/pull/15111/commits/9b45211d47d3915a4cf6a21a6ef4cca81d0c5858)
### Part 2 AppEmbeddedSDK
The main changes are listed below:
1. [**The Work in Apps.engine Repo**](https://github.com/RocketChat/Rocket.Chat.Apps-engine/pull/132)
    - [Add AppEmbeddedSDK](https://github.com/RocketChat/Rocket.Chat.Apps-engine/pull/132/commits/b9e3eba8ea6fd6523524d881308b4e84aa15bfe9)
2. [**The Work in Rocket.Chat Repo**](https://github.com/RocketChat/Rocket.Chat/pull/15140)
    - [Add SDK Handler to solve requests from the game](https://github.com/RocketChat/Rocket.Chat/pull/15140/commits/5cab7b97c18bdf50b691c550a7c9775b25e1339b)
### Part 3 WebHooks
The main changes are listed below:
1. [**The Work in Apps.engine Repo**](https://github.com/RocketChat/Rocket.Chat.Apps-engine/pull/132)
    - [Add IWebHooks interface](https://github.com/RocketChat/Rocket.Chat.Apps-engine/pull/132/commits/111579d64570b82583fdb4a8d85a1929d1795126)
2. [**The Work in Rocket.Chat Repo**](https://github.com/RocketChat/Rocket.Chat/pull/15140)
    - [Add webhooks handler](https://github.com/RocketChat/Rocket.Chat/pull/15140/commits/364115952b2941f975a180d36fdbbdf64d0cdccf)
    - [Post events to target webhook urls](https://github.com/RocketChat/Rocket.Chat/pull/15140/commits/980c5d2ba62a9f47ba30bed0582d1e19c5e6e27d)
### Part 4 Invitations
The main changes are listed below:
1. [**The Work in Rocket.Chat Repo**](https://github.com/RocketChat/Rocket.Chat/pull/15179)
    - [Add invite friends button](https://github.com/RocketChat/Rocket.Chat/pull/15179/commits/e77894ae1bc3bdc91f6434630c0fb9a94cc6ff05)
    - [Add invite friends modal](https://github.com/RocketChat/Rocket.Chat/pull/15179/commits/caf9fcfe761af8a175a7262c552849836e4a6d44)
    - [Implement Invite Players](https://github.com/RocketChat/Rocket.Chat/pull/15179/commits/0d0161983136c98950a4276ca2f9335e1e0ab961)

### Part 5 Persistence
The main changes are listed below:
1. [**The Work in Apps.engine Repo**](https://github.com/RocketChat/Rocket.Chat.Apps-engine/pull/134)
    - [Add appId to IExternalComponent interface](https://github.com/RocketChat/Rocket.Chat.Apps-engine/pull/134/commits/832a2545d4e9be5bbcb828b2f9e3986ac91a2068)
2. [**The Work in Rocket.Chat Repo**](https://github.com/RocketChat/Rocket.Chat/pull/15223)
    - [Apply currentExternalComponent to maintain the opened externalComponent state](https://github.com/RocketChat/Rocket.Chat/pull/15223/commits/ba94ec65a1548d768d7a65c28bd0788f57cdbe13)
    - [Implement server side externalComponent persistence lib](https://github.com/RocketChat/Rocket.Chat/pull/15223/commits/19d1bb11bf5b145d6c69d10bd8eee3dc6a6fe31c)
    - [Update server side externalComponent persistence](https://github.com/RocketChat/Rocket.Chat/pull/15223/commits/d78a3aa8bdf0a39f5873746fe43dbc9f5c49a04e)
    - [Add client side externalComponent persistence](https://github.com/RocketChat/Rocket.Chat/pull/15223/commits/e32f637397d5da12ef6e745000fb6329c606a2a3)
    - [Update AppEmbeddedSDk persistence endpoints](https://github.com/RocketChat/Rocket.Chat/pull/15223/commits/20e124296e25f65f34ed8a6952d97a710f6d9840)