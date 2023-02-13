# QRCode
|Responsibilities|Collaborators|
|---|---|
|Keeps unique id||
|Keeps unique image||
|Keeps score||
|May keep have geolocation||
|May keep location comment||

# Account

## AccountDB
|Responsibilities|Collaborators|
|---|---|
|Create new accounts in the Firebase Firestore Database|AccountDBConnector|
|Create/add/delete all values from accounts in Firebase Firestore database|NewCodeController|
|Maintain all account values in Firebase Firestore database|LeaderboardsController|
|Read all account values in Firebase Firestore database|Account|
||FriendsController|

## AccountsDBConnector
|Responsibilities|Collaborators|
|---|---|
|Connects to the Firebase Firestore database|AccountDB|

## AccountController
|Responsibilities|Collaborators|
|---|---|
|Store (non-code) account information for use by AccountActivity|AccountDB|
||AccountActivity|

## AccountActivity
|Responsibilities|Collaborators|
|---|---|
|Display account geolocation preference|AccountController|
|Display username|
|Display contact information|


## Account
|Responsibilities|Collaborators|
|---|---|
|Keeps a list of QRCodes|QRCode|
|Keeps a list of friends||
|Keeps a unique username||
|Keeps a user rank||
|Keeps a geolocation preference||
|Keeps contact information||

# NewAccount

## NewAccountActivity
|Responsibilities|Collaborators|
|---|---|
|Allow user to input username|NewAccountController|
|Allow user to input contact information||
|Gives alert if username is already in use||

## NewAccountController
|Responsibilities|Collaborators|
|---|---|
|Tell the AccountsDB about the addition of a new user in NewAccountActivity|AccountDB|
|Check if username from NewAccountActivity is unique in AccountDB|NewAccountActivity|

# NewCode

## NewCodeController
|Responsibilities|Collaborators|
|---|---|
|Activate photo camera in CameraCodeActivity and PhotoActivity|CameraCodeActivity|
|Scan QRCodes in CameraCodeActivity camera view|ScannedCodeActivty|
|Send user from CameraCodeActivity to ScannedCodeActivity on scan|CodeInterpreter|
|Send scanned QRCode to CodeInterpreter and receive new QRCode|QRCode|
|Send new QRCode to ScannedCodeActivity|PublicQRCodesDB|
|Send new QRCode from GeoAndCommentActivity to AccountDB and PublicQRCodesDB and updates database and controller stats accordingly accordingly|AccountsDB|
|Tell PublicQRCodesDB if a created the user allow for a QRCodes geolocation||

## CodeInterpreter
|Responsibilities|Collaborators|
|---|---|
|Determine the score of any valid inputed code|NewCodeController|
|Determine image from any valid inputed code|QRCode|
|Determine name from any valid inputed code||
|Create QRCode object||

## CameraCodeActivity
|Responsibilities|Collaborators|
|---|---|
|Display phone camera view|NewCodeController|
||ScannedCodeActivity|

## ScannedCodeActivity
|Responsibilities|Collaborators|
|---|---|
|Display score,image, and name of QRCode|NewCodeController|
|Allow user to take photo of location or not (in PhotoActivity), then finalize code in GeoAndCommentActivity|CameracodeActivity|
||PhotoActivity|
||GeoAndCommentActivity|

## PhotoActivity
|Responsibilities|Collaborators|
|---|---|
|Allow user to take photo|NewCodeController|
|Allow user to confirm taken photo and finalize (go to GeoAndCommentAcitivty) or retake|ScannedCodeActivity|
||GeoAndCommentActivity|

## GeoAndCommentActivity
|Responsibilities|Collaborators|
|---|---|
|Display score,image, and name of QRcode|ScannedCodeActivity|
|Allow user to choose whether they want their geolocation recorded|PhotoActivity|
|Allow user to comment on location (or leave blank)|QRCode|
|Allow user to submit QRCode and add it to their stored codes|NewCodeController|

# MyCodes

## MyCodesController
|Responsibilities|Collaborators|
|---|---|
|Store Account QRCodes from AccountDB|AccountDB|
|Send QRCodes information to MyCodesActivity and MyCodesOnClickActivity||
|Calculate QRCode quantity and total score|

## MyCodesActivity
|Responsibilities|Collaborators|
|---|---|
|Display list of QRCodes|MyCodesController|
|Allow user to sort QRCodes|MyCodesOnClickActivity|
|Allow user to click on specific code||
|Display quantity of QRCodes||
|Display total account score||

## MyCodesOnClickActivity
|Responsibilities|Collaborators|
|---|---|
|Display more information on selected QRCode|MyCodesActivity|
||MyCodesController|

# Friends

## FriendsController
|Responsibilities|Collaborators|
|---|---|
|Store account's list of friends|AccountDB|
|Get friend's account information on request||

## FriendsActivity
|Responsibilities|Collaborators|
|---|---|
|Display list of account friends|FriendsController|
|Allow user to click on specific friend and go to FriendsCodesActivity|FriendsCodesActivity|
|Allow user to view leaderboards||

## FriendsCodesActivity
|Responsibilities|Collaborators|
|---|---|
|Display friend's list of QRCodes|FriendsController|
|Display friend's contact information|FriendsActivity|

# Leaderboard

## LeaderboardController
|Responsibilities|Collaborators|
|---|---|
|Grab and store top 10 usernames and associated score|LeaderboardActivity|
|Grab and store user ranking|AccountsDB|
|Grab extra selected account information from AccountsDB on request||

## LeaderboardActivity
|Responsibilities|Collaborators|
|---|---|
|Display 10 usernames with the highest scores|LeaderboardController|
|Display user score ranking compared to other users||
|Allow user to click on individual top users for more information on them||

# Maps

## MapsController
|Responsibilities|Collaborators|
|---|---|
|Get current location if allowed|MapsActivity|
|Gather nearby QRCodes from PublicQRCodesDB|PublicQRCodesDB|

## MapsActivity
|Responsibilities|Collaborators|
|---|---|
|Display only a warning if location settings are off|MapsController|
|Display map of QRCodes scanned in your area||
|Display search button to refresh search||
|Allow user to click on list view button to see locations display in a list format||
|Allow user to click on individual location to see other users that have found it and possible geolocation comment||

# PublicQRCodes

## PublicQRCodesDB
|Responsibilities|Collaborators|
|---|---|
|Adds new QRCodes with users who found it to Firebase Firestore database|PublicQRCodesDBConnector|
|Updates users that have found QRCodes in Firebase Firestore database|QRCode|
|Reads QRCodes and usernames from Firebase Firestore database||

## PublicQRCodesDBConnector
|Responsibilities|Collaborators|
|---|---|
|Connects to the Firebase Firestore database|PublicQRCodesDB|