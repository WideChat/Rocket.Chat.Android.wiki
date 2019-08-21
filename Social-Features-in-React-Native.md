# Documents
[Design Document](https://docs.google.com/document/d/1tQaNL7LiOTjU1KunVngqxqvKV5tHC344Cwd9fMz6j8g/edit#heading=h.fa74z8yh4ocy)
# Pull Requests: 
#### They include required information and demo videos.
## [Newsfeed](https://github.com/Kailash0311/Rocket.Chat.ReactNative/pull/2)
* ### [Completed] Follow and Following
   + #### [GIF for Follow/Following](https://user-images.githubusercontent.com/34206972/60037432-22ef1000-96cf-11e9-97e1-6d0a0a206626.gif)
   + The work contains the following: 
     -  A follow button on the profile view of the user.
     - In the same view, the # of followers and following are also present, which on pressing will show the number of followers and following.
     - Beside each user there will be an option to follow (`plus` if you're not following and `check` if you're already following which can be toggled either ways.).
     - User can search for followers and direct message them from tapping the user.
     -  User can see his/her own follow/following by going into the profile section.
     - **Updated to the latest data schema as per the Rocket.Chat server.**
## [Service Accounts](https://github.com/Kailash0311/Rocket.Chat.ReactNative/pull/3)
* ### [Completed] &nbsp;Creation of SAs &nbsp; (Demo in the PR)
  + User can create service account from the app after entering name(required), username(required), password(required) and description(optional)
* ### [In progress]  Switch between service Account &nbsp; (Demo in the PR)
  + UI complete.
  + User can know the # of unread messages his service accounts without opening the service account.
* ### [Completed]  Complete Service Accounts Directory
  + Service Accounts can be found in the directory now apart from the usual users and channels.
  + Shows the number of subscribers and on clicking, you are subscribed and redirected to the service account 
    direct room.
## [Articles](https://github.com/Kailash0311/Rocket.Chat.ReactNative/pull/4)
Since the URL for articles(ghost) is different, we decided to add webviews instead of native screen.
* ### [Completed]  WebView where you can see the person's public articles.
* ### [Completed]  WebView (with backhandlers for android) where you can see your own articles or all articles(if you're an admin). You can write articles from mobile now.

## TODO
* Make a back button in webview for articles for iOS.
* Co-ordinate with Service Accounts on the server to complete the switching between the service accounts.(One tap Login)
* Write Detox Tests.
# Misc: 
* Repo: [kailash0311/Rocket.Chat.ReactNative](https:github.com/Kailash0311/Rocket.Chat.ReactNative)
* [MidTerm Presentation](https://docs.google.com/presentation/d/1ZTIGjaUvun1FYEwqbyw9Kz2e8DMXET_77whDSAk5euc/edit?usp=sharing)
* [MidTerm Video Demo](https://drive.google.com/file/d/1hM7msDUUlM8PP3nV6Lh4Ns8fR7NNsfs2/view?usp=sharing)
* Download the apk from [here](https://webapp.diawi.com/install/XzcJvW)