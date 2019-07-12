How to do a new release:
------

- First, merge the final PR. This will trigger CircleCI to run a build (https://circleci.com/gh/WideChat). If "build-kotlin-sdk" passes, it will move onto the next three builds which run in parallel. "code-analysis" will always fail (at this point), but "build-play-apk" and "build-foss-apk" should pass.

- If there are any failures, look at the log and try to figure out what the issue is. If it seems as though there is no issue, build again because CircleCI is often flakey.

- Note: every PR/commit to veranda branch will trigger a run in CircleCI. Steps in this run can be seen here: https://github.com/WideChat/Rocket.Chat.Android/blob/veranda/.circleci/config.yml

- Next, go into your terminal and sync with the latest veranda upstream to your local machine. 
     - `git checkout veranda`
     - `git pull origin veranda`

- After doing this, increment the build number: app/build.gradle (look at previous commits for guidance). Change two things: versionCode and versionName. The code is what is used by the app store so don't forget to increment this higher in order to signal that there has been an update.

- While it is not good practice to commit changes without a PR, it is okay to do this in this case because it is a simple change so you can just push up to veranda.
     - `git add -u`
     - `git commit -m "increment buildnum v0.6.5"`
     - `git push origin veranda`

- Pushing to veranda will trigger CircleCI to run again. After checking that everything passes, add a tag to this new release and push the new tag.
     - `git tag -a v0.6.5 -m "remove connected state banner; etc."`
     - `git push origin v0.6.5`

- Next, go to "Artifacts" in CircleCI for build-play-apk and download two files to your local machine: app-play-release.apk and app.aab. Rename these based on the new release version and our naming protocol ex. ViasatConnectBundle_v0.6.5.aab, ViasatConnect_v0.6.5.apk.

- Lastly, go to the releases page on git and "Draft a new release." For the tag version, add the new version number (should be an existing tag). For the release title, follow our naming protocol ex. Version 0.6.5. Then, describe the release by adding notes about any features that were added and any bugs that were fixed. Attach the binaries (.aab and .apk files) and check for that "This is a pre-release" and you're done. Publish release!