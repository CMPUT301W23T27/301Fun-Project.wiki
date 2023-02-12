Classes:

NewAccountActivity
|Responsibilities|Collaborators|
|---|---|
|Allow user to input username|NewAccountController|
|Allow user to in put contact information||
|Gives alert if username is already in use||

NewAccountController
|Responsibilities|Collaborators|
|---|---|
|Tell the AccountsDB about the addition of a new user in NewAccountActivity|GlobalAccountsDB|
|Check if username from NewAccountActivity is unique in AccountDB|NewAccountActivity|

AccountDB
|Responsibilities|Collaborators|
|---|---|
|Create new accounts in the Firebase Firestore Database|AccountDBConnector|
|Create and add QRCode to accounts in Firebase Firestore database|NewCodeController|
|Read values of accounts QRCodes in Firebase Firestore database|QRCode|
|Delete QRCode from accounts in Firebase Firestore database||
|Create and add friends to accounts in Firebase Firestore database||
|Delete friends from accounts in Firebase Firestore database||

AccountsDBConnector
|Responsibilities|Collaborators|
|---|---|
|Connects to the Firebase Firestore database|AccountDB|

Account
|Responsibilities|Collaborators|
|---|---|
|Has a list of QRCodes||
|Has a list of friends||
|Has a unique username||
|Has geolocation preference||
|Has contact information||

NewCodeController
|Responsibilities|Collaborators|
|---|---|
|Activate photo camera in CameraCodeActivity and PhotoActivity|CameracodeActivity|
|Scan QRCodes in CameraCodeActivity camera view|ScannedcodeActivty|
|Send user from CameraCodeActivity to ScannedcodeActivity on scan|CodeInterpreter|
|Send scannedcode to CodeInterpreter and receive new QRCode|QRCode|
|Send new QRCode to ScannedCodeActivity|PublicQRCodes|
|Send QRCode from GeoAndCommentActivity to UserCodesDB||
|Tell PublicQRCodesDB if a created the user allow for a QRCodes geolocation||

CodeInterpreter
|Responsibilities|Collaborators|
|---|---|
|Determine the score of any inputed QRCode|NewCodeController|
|Determine image from any inputed QRCode|QRCode|
|Determine name from any inputed QRCode||
|Create QRCode object||

CameraCodeActivity
|Responsibilities|Collaborators|
|---|---|
|Display phone camera view|NewCodeController|
||ScannedCodeActivity|

ScannedCodeActivity
|Responsibilities|Collaborators|
|---|---|
|Display score,image, and name of QRcode|NewCodeController|
|Allow user to take photo of location or not (in PhotoActivity), then finalize code in GeoAndCommentActivity|CameracodeActivity|
||PhotoActivity|
||GeoAndCommentActivity|

PhotoActivity
|Responsibilities|Collaborators|
|---|---|
|Allow user to take photo|NewCodeController|
|Allow user to confirm taken photo and finalize (go to GeoAndCommentAcitivty) or retake|ScannedCodeActivity|
||GeoAndCommentActivity|

GeoAndCommentActivity
|Responsibilities|Collaborators|
|---|---|
|Display score,image, and name of QRcode|ScannedCodeActivity|
|Allow user to choose whether they want their geolocation recorded|PhotoActivity|
|Allow user to comment on location (or leave blank)|QRCode|
|Allow user to submit QRCode and add it to their stored codes||

QRCodes
|Responsibilities|Collaborators|
|---|---|
|Has unique id||
|Has unique image||
|Has score||
|May have geolocation||
|May have location comment||

PublicQRCodesDB
|Responsibilities|Collaborators|
|---|---|
|Adds new QRCodes with users who found it to Firebase Firestore database|PublicQRCodesDBConnector|
|Updates users that have found QRCodes in Firebase Firestore database||
|Gets QRCodes and user from Firebase Firestore database||

PublicQRCodesDBConnector
|Responsibilities|Collaborators|
|---|---|
|Connects to the Firebase Firestore database||


AccountController
|Responsibilities|Collaborators|
|---|---|
|Store (non-code) account information for use by AccountActivity|AccountDB|
||AccountActivty|


AccountActivity
|Responsibilities|Collaborators|
|---|---|
|Display account geolocation preference|AccountController|
|Display username|
|Display contact information|

MyCodesController
|Responsibilities|Collaborators|
|---|---|
|Store Account QRCodes from AccountDB|AccountDB|
|Send QRCodes information to MyCodesActivity and MyCodesOnClickActivity||
|Calculate QRCode quantity and total score|


MyCodesActivity
|Responsibilities|Collaborators|
|---|---|
|Display list of QRCodes|MyCodesController|
|Allow user to sort QRCodes|MyCodesOnClickActivity|
|Allow user to click on specific code||
|Display quantity of QRCodes||
|Display total account score||


MyCodesOnClickActivity
|Responsibilities|Collaborators|
|---|---|
|Display more information on selected QRCode|MyCodesActivity|
||MyCodesController|

FriendsController
|Responsibilities|Collaborators|
|---|---|
|Store account's list of friends|AccountDB
|Get and store friend's account information on request||

FriendsActivity
|Responsibilities|Collaborators|
|---|---|
|Display list of account friends|FriendsController|
|Allow user to click on specific friend and go to FriendsCodesActivity|FriendsCodesActivity|
|Allow user to view leaderboards||

FriendsCodesActivity
|Responsibilities|Collaborators|
|---|---|
|Display friend's list of QRCodes|FriendsController|
|Display friend's contact information|FriendsActivity|

LeaderboardsActivity
|Responsibilities|Collaborators|
|---|---|

MapsActivity
|Collaborators|Responsibilities|
|----|---|