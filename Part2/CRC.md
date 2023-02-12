Classes:

NewCodeController
|Responsibilities|Collaborators|
|---|---|
|Activate photo camera in CameraCodeActivity and PhotoActivity|CameracodeActivity|
|Scan QRCodes in CameraCodeActivity camera view|ScannedcodeActivty|
|Send user from CameraCodeActivity to ScannedcodeActivity on scan|CodeInterpreter|
|Send scannedcode to CodeInterpreter and receive new QRCode|QRCode|
|Send new QRCode to ScannedCodeActivity||
|Send QRCode from GeoAndCommentActivity to UserCodesDB||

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
Collaborators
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

UserCodesDB
|Responsibilities|Collaborators|
|---|---|
|Create and add QRCode to user account in Firebase Firestore database|NewCodeController|
|Read values of QRCode in Firebase Firestore database|QRCode|
|Delete QRCode from user account in Firebase Firestore database|UserCodesDBConnector|

UserCodesDBConnector
|Responsibilities|Collaborators|
|---|---|
|Connects to the Firebase Firestore database|UserCodesDB|

QRCodes
|Responsibilities|Collaborators|
|---|---|
|Has unique id||
|Has unique image||
|Has score||
|May have geolocation||
|May have location comment||

AccountActivity
|Responsibilities|Collaborators|
|---|---|

MyCodesActivity
|Responsibilities|Collaborators|
|---|---|

MyCodesOnClickActivity
|Responsibilities|Collaborators|
|---|---|

FriendsActivity
|Responsibilities|Collaborators|
|---|---|

FriendsCodesActivity
|Responsibilities|Collaborators|
|---|---|

LeaderboardsActivity
|Responsibilities|Collaborators|
|---|---|

MapsActivity
|Collaborators|Responsibilities|
|----|---|