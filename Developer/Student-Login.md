# STUDENT LOGIN NOTES

* When the system is running, students will access via URL, and the student login functionality is the "default route"
* student will be able to access any of the projects in their classroom for commenting
* student will be able to edit any project their group owns
* initial screen on connect: LOGIN: [enter token id]
* the GROUPID is settable by the teacher
* token format TEACHER-GROUPNAME-HASH-STUDENT. Note: currently the last field is not calculated as part of the HASH, and is used more of a comment
* Do the researchers want to know individual student work versus group student work? Ben has to see if we need to track student identities across multiple days. Do stickies have to have student names also so people can track conversations?
* Maybe we track individual students behind-the-scenes and scrub data
* "new stuff since last login"

LOGIN SCREEN SEQUENCE
1. login screen: welcome to system, enter your login identification, click submit
1A. incorrect token, prompt for checking
2. show list of MODELS that you own, list of MODELS that belong to CLASS that you can view
3. CLICK ITEM to OPEN or CLICK CREATE a NEW MODEL
4. OPEN -> APP. App has READ ONLY VIEW NO SAVE COMMENTING OK, or FULL EDITABLE
5. CREATE NEW MODEL. It's empty, there's no other framing elements for the student to pick. A "Model" is sassociated with the group that created it, and has all its elements and title.ADMDATA

LOGOUT HOW?
* Implicit logout - student closes browser
* note: relogging during same session generates new sockid, but the group token will make it clear that it's part of the same set of transactions, as will the logged IP address
* On MODEL view: choose RETURN TO MODEL LIST
* On MODEL LIST view: Logout to Sign on Screen
* admin feature: force logout 
* admin feature: list connected students by device
* admin feature: load models and comment

QUESTIONS for TEAM
* Do you need to keep track of individual student identities across multiple days anda cross multiple devices?
* Are you commenting as a group or as an individual?
* "Model" or "Project"?
