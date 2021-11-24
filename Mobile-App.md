## Log In Screen
* When user enter last digit of `Mobile number` keyboard should be auto down(Hide).
* The `Continue` button will be un-clickable with light colour shadow. When a user starts to enter mobile no. then only the Continue button should become clickable and colour will change from Light to dark.
* Cancel icon at last to remove mobile no. at one go. But this cancel icon will come only when the user enters at least 1 numeric digit.

## OTP Screen
* Must need `Auto Read` of OTP Feature.
* When the user enters the last digit of OPT, the keyboard should be `auto down`(This case is particularly happen when a user enters OTP manually in case of OTP delivery failed or Late OTP delivery).
* `Verify OTP` button will be un-clickable with light colour shadow. When a user starts to enter OTP then-only `Verify OTP` button should become clickable and light to dark colour shadow.
* When a user enters all digits of OTP then its verification process should auto start. Show message : `Invalid OTP` if entered OTP is wrong.
* With `OTP time up`, the time up watch icon will be replaced by the `Resend OTP` button and Verify button will also be there. 

## Exit from the app
* Users will exit from the app only from Home Screen. We will give notification. Press back again to exit. With every back button, the user will gradually land on the Home screen.
* Do not expire `USER SESSION` automatically after certain amount of time. `SESSION` will expire ONLY when User `LOGOUT` manually from app. * In most of the cases after OTP verification, User will land directly on the home screen._(Some Exception cases may arise based on Requirement)_

## Contact Sync
* Sync all contacts for the First time only in one devise per user.
* After successful contact sync, Sync only newly added/updated contacts. **(DO NOT SYNC ALL CONTACTS EACH TIME)**
* Double rendering of contacts should not happen.


