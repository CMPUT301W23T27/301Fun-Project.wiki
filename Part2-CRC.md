# QRCode

## QRCode
|Responsibilities|Collaborators|
|---|---|
|Keeps unique id||
|Keeps generated image based on unique id||
|Keeps score||
|May keep geolocation||
|May keep location photo||
|May keep location comment||

# Account

## AccountDB
|Responsibilities|Collaborators|
|---|---|
|Create new accounts in the Firebase Firestore Database|AccountDBConnector|
|Create/add/delete all values from accounts in Firebase Firestore database|Account|
|Maintain all account values in Firebase Firestore database|QRCodes|
|Read all account values in Firebase Firestore database||

## AccountsDBConnector
|Responsibilities|Collaborators|
|---|---|
|Connects to the Firebase Firestore database|AccountDB|

## Account
|Responsibilities|Collaborators|
|---|---|
|Keeps a list of QRCodes|QRCode|
|Keeps a list of friend usernames||
|Keeps a unique username||
|Keeps a user rank||
|Keeps a geolocation preference||
|Keeps contact information||

# ViewAccount

## ViewAccountController
|Responsibilities|Collaborators|
|---|---|
|Gets, stores and updates account information from AccountDB for use by ViewAccountActivity|AccountDB|
|Tell AccountDB about any changes to user account in ViewAccountActivity|ViewAccountActivity|
||Account|

## ViewAccountActivity
|Responsibilities|Collaborators|
|---|---|
|Display account geolocation preference and option to change it|ViewAccountController|
|Display username||
|Display contact information||

# NewAccount

## NewAccountController
|Responsibilities|Collaborators|
|---|---|
|Tells the AccountDB about the addition of a new account in NewAccountActivity|AccountDB|
|Checks if username from NewAccountActivity is unique in AccountDB|NewAccountActivity|
|Create new account object|Account|

## NewAccountActivity
|Responsibilities|Collaborators|
|---|---|
|Allow user to input username|NewAccountController|
|Allow user to input contact information||
|Gives alert if username is already in use||

# AddCode

## AddCodeController
|Responsibilities|Collaborators|
|---|---|
|Activate photo camera in CameraCodeActivity and PhotoActivity|CameraCodeActivity|
|Scan QRCodes in CameraCodeActivity camera view|ScannedCodeActivity|
|Send user from CameraCodeActivity to ScannedCodeActivity on scan|CodeInterpreter|
|Send scanned QRCode to CodeInterpreter and receive new QRCode|QRCode|
|Send new QRCode to ScannedCodeActivity|PublicQRCodesDB|
|Send new QRCode from GeoAndCommentActivity to AccountDB and PublicQRCodesDB and updates database and controller stats accordingly accordingly|AccountsDB|
|Tell PublicQRCodesDB if a created the user allow for a QRCodes geolocation|Account|

## CodeInterpreter
|Responsibilities|Collaborators|
|---|---|
|Determine the score of any valid inputed code|AddCodeController|
|Determine image from any valid inputed code|QRCode|
|Determine name from any valid inputed code||
|Create QRCode object||

## CameraCodeActivity
|Responsibilities|Collaborators|
|---|---|
|Display phone camera view|AddCodeController|
||ScannedCodeActivity|

## ScannedCodeActivity
|Responsibilities|Collaborators|
|---|---|
|Display score, image, and name of QRCode|AddCodeController|
|Allow user to take photo of location or not (in PhotoActivity), then finalize code in GeoAndCommentActivity|CameracodeActivity|
||PhotoActivity|
||GeoAndCommentActivity|

## PhotoActivity
|Responsibilities|Collaborators|
|---|---|
|Allow user to take photo|AddCodeController|
|Allow user to confirm taken photo or retake|ScannedCodeActivity|
||GeoAndCommentActivity|

## GeoAndCommentActivity
|Responsibilities|Collaborators|
|---|---|
|Display score, image, and name of QRCode|ScannedCodeActivity|
|Allow user to choose whether they want their geolocation recorded|PhotoActivity|
|Allow user to comment on location (or leave blank)|QRCode|
|Allow user to submit QRCode and add it to their stored codes|AddCodeController|

# MyCodes

## MyCodesController
|Responsibilities|Collaborators|
|---|---|
|Gets, stores and updates user Account QRCodes from AccountDB|AccountDB|
|Tells AccountDB about any deleted QRCodes|MyCodesActivity|
|Calculates QRCode quantity and total score|PublicQRCodesDB|
|Checks and store a QRCode's users who've found it, geolocation photo and comments when clicked|Account|
|Sorts the QRCodes based on highest and lowest score|QRCode|

## MyCodesActivity
|Responsibilities|Collaborators|
|---|---|
|Display list of QRCodes|MyCodesController|
|Allow user to sort QRCodes based on highest and lowest score||
|Allow user to click on specific code||
|Allow user to delete any QRCode||
|Allow user to click on individual QRCodes to display account that have also found it possible geolocation and comments||
|Display quantity of QRCodes||
|Display total account score||

# Friends

## FriendsController
|Responsibilities|Collaborators|
|---|---|
|Gets, stores and updates user's list of friend usernames|AccountDB|
|Get other user's account information from AccountDB on request|FriendsActivity|
|Tell AccountDB about any new friends added|Account|

## FriendsActivity
|Responsibilities|Collaborators|
|---|---|
|Display list of account friend usernames|FriendsController|
|Allow user to click on specific friend username to view their account information, and add as friend if not added already||
|Allow user to view leaderboards||
|Allow user to search for a specific account name and view if it exists||

# Leaderboard

## LeaderboardController
|Responsibilities|Collaborators|
|---|---|
|Gets, stores and updates top 10 user's username, ranking, and associated score|LeaderboardActivity|
|Gets, stores and updates user ranking|AccountsDB|
|Gets extra selected account information from AccountsDB on request|Account|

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
|Gets, stores and updates current location if allowed|MapsActivity|
|Gather nearby QRCodes from PublicQRCodesDB|PublicQRCodesDB|
||QRCode|
||Account|

## MapsActivity
|Responsibilities|Collaborators|
|---|---|
|Display only a warning if location settings are off|MapsController|
|Display map of QRCodes scanned in your area||
|Display search button to refresh search||
|Allow user to click on list view button to see locations displayed in a list format||
|Allow user to click on individual location to see other users that have found it and possible geolocation photos and comments||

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