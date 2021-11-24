## Action Performed Notification
* When any action gets performed(`Add` / `Update` / `Delete`), system should display proper FLASH Notification Messages.
* On browser back button, system should display latest details** (DO NOT DISPLAY OLD DETAILS)**.
* ### DELETE Feature
     * When DELETE action gets performed display confirmation popup to user with proper warning message and Based on the chosen action perform the action.
     * Try to use [SWAL](https://sweetalert2.github.io/) library for confirmation popup**(DO NOT USE JAVASCRIPT CONFIRMATION ALERT BOX)**.
* CANCEL Feature
     * When user tries to `leave` a page or click on `CANCEL` button, use a `DIRTY` check to notify a warning message of data loss.
     * Mostly use [Are You Sure?](https://plugins.jquery.com/are-you-sure/) jQuery Plugin.
     * For ex:
        1. If User modifies details on a page & Tries to leave page, Display warning notification with confirmation. Perform action based on the selection by user.
        2. If User modifies details on a page & rolls it back, Do not display any notification.
