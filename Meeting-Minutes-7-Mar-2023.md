# Meeting Minutes Mar 7/2023

Meeting March 7 8-9pm

# Participants

Everyone

# Progress

@Everyone 

- Get everything on github
- Review github sent from Devi
    - try to match how they organized their folders

Joel

- ~~finish scoring system based on hash~~
- unique ID name

Grace

- ~~get mycodes page done~~ Navbar working universally throughout app

Martin

- ~~get permissions working~~
- ~~translate contents of QR code to hash, give hash to Joel’s~~
- ~~navbar w/Grace~~

Ian H

- ~~did XML for taking a photo~~
- ~~filters, sorting w/Grace~~

Mostafa

- ~~try to get Firestore working~~ completely
- ~~finish XML page~~

Ian M

- ~~finish XML page~~
- ~~figure out storage of geolocation (coordinates)~~
    - almost done just needs maps

# Action Items

Mostafa

- Continue with firebase

Joel

- Player can see a list of all the QR codes they have added to their account - Grace & Joel W firebase
- **The player is able to scan a QR code and receive a score-** Joel: To-do: Interpret image
- Upon hitting submit, the code is added to their account and the Player is brought to the "My Codes" page- Ian M. & Joel
- Upon hitting submit, the code is added to their account and the Player is brought to the "My Codes" page- Joel W
- The photo and geolocation information is correctly associated with the QR code in the player's account- Joel W
- The unique name should be displayed alongside the score and visual representation- Joel&Grace
- Each QR code displayed on the page has a unique visual representation that is specific to that code- Joel&Grace
- The visual representation is displayed alongside the name and score: Joel&Grace
- The unique name should be generated automatically based on the QR code's data and is not editable- Joel&Grace
- The unique name should be consistent across all players who have scanned the same code -Joel&Grace
- The player should be able to view their score from the scanned code, but not the code itself: To-Do- Player cannot see score yet
Joel&Grace
- The player should be aware that the actual code is not being stored Joel&Grace

Ian H

- On page, there is a display at the bottom showing the number of QR codes scanned- Ian H.
- The number updates when the player adds or removes a code- Ian H.
- If they agree, they are able to take a photo- Ian H.
- The player can retake the photo until they are satisfied- Ian H.
- If the player chooses to confirm, they are taken to the location/comment page- Ian H
- If they decline to take a photo, they are brought directly to the location/comment page- Ian H.
- The player can retake the photo until they are satisfied- Ian H.
- If the player chooses to confirm, they are taken to the location/comment page- Ian H.
- If they decline to take a photo, they are brought directly to the location/comment page- Ian H.
- The player can sort their codes from highest to lowest- Almost complete- Ian H.
- On the page, there is a display at the bottom of the screen showing
the sum of scores of all the QR codes the player has scanned- Ian H.
- The sum updates when the player adds a new code- Ian H.

Ian M

- The player can decide whether to add location or to comment- Ian M.
- The player is able to access the information about a specific code from "My Codes" page: MyCodes needs to be done- Ian M.
- The comment is correctly associated with the QR code in the player's account- Ian M.
- Upon hitting submit, the code is added to their account and the Player is brought to the "My Codes" page- Ian M. & Joel
- Player can click on a code and be taken to a new fragment with more info- Ian M.
- The player can choose to delete the code- Ian M.
- The code is removed from their account and the player is returned to "My Codes" page- Ian M.
- The player can choose whether to add a photo, location and comment - Take a photo needs to be done, backend for firebase- Ian M & Ian H.
- The player is able to confirm their choices updating their "my codes" page- Ian M
- The account page should have the option to turn off geolocation- Ian M.
- The player should be able to turn the geolocation on and off by
clicking the toggle switch on the comment/location page when adding a
new code To-do: Backend Ian M.

Martin

- The player should be able to navigate to the account page Martin (XML) Navigation-Grace

Grace

- Player is able to access "My Codes" page- Grace M.
- The player is able to navigate to the camera page- Grace camera to plus button
- **The camera page is able to detect the QR code**
- On the "My Codes" page, each QR code should have a unique human-readable name: Connect name to mycodes - Grace
    - retrieving from firebase
- The unique name should be displayed alongside the score and visual representation
    - bitmap load into imageview- Ian H.
- **The unique name should be generated automatically based on the QR code's data and is not editable- Joel**
- The unique name should be consistent across all players who have scanned the same code -Joel&Grace - for next part 4
- Each QR code displayed on the page has a unique visual representation that is specific to that code- Joel
- The visual representation is displayed alongside the name and score: Ian H has started
- The player should be able to view their score from the scanned code, but not the code itself: To-Do- Player cannot see score yet- Joel&Grace
- The player should be aware that the actual code is not being stored Joel&Grace

---

UI tests

object is passed properly and switching screens