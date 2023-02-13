# QRCode

## QRCode
|Responsibilities|Collaborators|
|---|---|
|Keeps unique id||
|Keeps generated image||
|Keeps score||
|May keep geolocation||
|May keep location photo||
|May keep location comment||

# Account

## AccountDB
|Responsibilities|Collaborators|
|---|---|
|Creates new accounts in the Firebase Firestore Database|AccountDBConnector|
|Creates/adds/deletes all values from accounts in Firebase Firestore database|Account|
|Maintains all account values in Firebase Firestore database|QRCodes|
|Reads all account values in Firebase Firestore database||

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
|Tells AccountDB about any changes to user account in ViewAccountActivity|ViewAccountActivity|
||Account|

## ViewAccountActivity
|Responsibilities|Collaborators|
|---|---|
|Displays account geolocation preference and option to change it|ViewAccountController|
|Displays username||
|Displays contact information and gives user ability the to change it or delete it||

# NewAccount

## NewAccountController
|Responsibilities|Collaborators|
|---|---|
|Tells the AccountDB about the addition of a new account in NewAccountActivity|AccountDB|
|Checks if username from NewAccountActivity is unique in AccountDB|NewAccountActivity|
|Creates new account object|Account|

## NewAccountActivity
|Responsibilities|Collaborators|
|---|---|
|Allows user to input username|NewAccountController|
|Allows user to input contact information||
|Gives alert if username is already in use||

# AddCode

## AddCodeController
|Responsibilities|Collaborators|
|---|---|
|Activates photo camera in CameraCodeActivity and PhotoActivity|CameraCodeActivity|
|Scans QRCodes in CameraCodeActivity camera view|ScannedCodeActivity|
|Sends user from CameraCodeActivity to ScannedCodeActivity on scan|CodeInterpreter|
|Sends scanned QRCode to CodeInterpreter and receive new QRCode|QRCode|
|Sends new QRCode to ScannedCodeActivity|PublicQRCodesDB|
|Sends new QRCode from GeoAndCommentActivity to AccountDB and PublicQRCodesDB and updates database and controller stats accordingly accordingly|AccountsDB|
|Tells PublicQRCodesDB if a created the user allow for a QRCodes geolocation|Account|

## CodeInterpreter
|Responsibilities|Collaborators|
|---|---|
|Determines the score of any valid inputed code|AddCodeController|
|Determines image from any valid inputed code|QRCode|
|Determines name from any valid inputed code||
|Creates QRCode object||

## CameraCodeActivity
|Responsibilities|Collaborators|
|---|---|
|Displays phone camera view|AddCodeController|
||ScannedCodeActivity|

## ScannedCodeActivity
|Responsibilities|Collaborators|
|---|---|
|Displays score, image, and name of QRCode|AddCodeController|
|Allows user to take photo of location or not (in PhotoActivity), then finalize code in GeoAndCommentActivity|CameracodeActivity|
||PhotoActivity|
||GeoAndCommentActivity|

## PhotoActivity
|Responsibilities|Collaborators|
|---|---|
|Allows user to take photo|AddCodeController|
|Allows user to confirm taken photo or retake|ScannedCodeActivity|
||GeoAndCommentActivity|

## GeoAndCommentActivity
|Responsibilities|Collaborators|
|---|---|
|Displays score, image, and name of QRCode|ScannedCodeActivity|
|Allows user to choose whether they want their geolocation recorded|PhotoActivity|
|Allows user to comment on location (or leave blank)|QRCode|
|Allows user to submit QRCode and add it to their stored codes|AddCodeController|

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
|Displays list of QRCodes|MyCodesController|
|Allows user to sort QRCodes based on highest and lowest score||
|Allows user to click on specific code||
|Allows user to delete any QRCode||
|Allows user to click on individual QRCodes to display account that have also found it possible geolocation and comments (from PublicQRCodesDB)||
|Displays quantity of QRCodes||
|Displays total account score||

# Friends

## FriendsController
|Responsibilities|Collaborators|
|---|---|
|Gets, stores and updates user's list of friend usernames|AccountDB|
|Gets, stores and updates other user's account information from AccountDB on request|FriendsActivity|
|Tells AccountDB about any new friends added|Account|

## FriendsActivity
|Responsibilities|Collaborators|
|---|---|
|Displays list of account friend usernames|FriendsController|
|Allows user to click on specific friend username to view their account information, and add as friend if not added already||
|Allows user to view leaderboards||
|Allows user to search for a specific account name and view if it exists||

# Leaderboard

## LeaderboardController
|Responsibilities|Collaborators|
|---|---|
|Gets, stores and updates top 10 user's username, ranking, and associated score|LeaderboardActivity|
|Gets, stores and updates user ranking|AccountDB|
|Gets, stores and updates extra selected account information from AccountsDB on request|Account|

## LeaderboardActivity
|Responsibilities|Collaborators|
|---|---|
|Displays 10 usernames with the highest scores|LeaderboardController|
|Displays user score ranking compared to other users||
|Allows user to click on individual top users for more information on them||

# Maps

## MapsController
|Responsibilities|Collaborators|
|---|---|
|Gets, stores and updates current location if allowed|MapsActivity|
|Gathers nearby QRCodes from PublicQRCodesDB|PublicQRCodesDB|
||QRCode|
||Account|

## MapsActivity
|Responsibilities|Collaborators|
|---|---|
|Displays only a warning if location settings are off|MapsController|
|Displays map of QRCodes scanned in your area||
|Displays search button to refresh search||
|Allows user to click on list view button to see locations displayed in a list format||
|Allows user to click on individual location to see other users that have found it and possible geolocation photos and comments||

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