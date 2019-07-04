## Documents

* [Proposal](https://docs.google.com/document/d/1RtCGcV2yZRvMgv1X5XFuPpRl6oex0mlSmTamSb9ZzkQ/edit?usp=sharing)
* [Contacts Sync User Interface Recommendations](https://docs.google.com/document/d/15IbGMyJJsqfnE9tcJwxMrcvbsqkb33peAbCkHI1HCvU/edit?usp=sharing)
* [Figma Wireframes and Prototype](https://www.figma.com/file/KUeWSAMi7LNTFHzS4YizrfNd/ios-contacts-in-react-native?node-id=0%3A1)

## Breakdown of Contacts Sync branch

* New Message interface
    * Header
        * Search
    * Group & Channel buttons
        * New Group interface
        * New Channel interface
    * Synced contacts
        * Integration
            * Server contacts
            * Device contacts
    * Unsynced contacts
        * Device contacts

## Firebase configuration for dynamic links

Universal links for the React Native client will be implemented using Firebase dynamic links. To function properly, the Firebase console needs 3 pieces of information regarding the iOS application:
1. Bundle identifier
2. App Store ID
3. Team ID

The bundle identifier is found in the Xcode project itself and is mandatory.

The App Store ID is found in the URL of the app's App Store page if it's published. It is used to direct the user to the app's download page if they don't have it on their device already. If the app is unpublished, a temporary App Store ID of any other published app may be used for testing as long as your app is already installed on the device.

The Team ID is found in the Apple Member Center under the provisioning profile.

Note:
* Universal links do not work if they are cut and pasted into a browser.
* Universal links cannot be tested on the iOS simulator.