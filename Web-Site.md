## Action Performed Notification
* When any action gets performed(`Add` / `Update` / `Delete`), system should display proper FLASH Notification Messages.
* On browser back button, system should display latest details **(DO NOT DISPLAY OLD DETAILS)**.

## Delete Feature
* When DELETE action gets performed display confirmation popup to user with proper warning message and Based on the chosen action perform the action.
* Try to use [SWAL](https://sweetalert2.github.io/) library for confirmation popup **(DO NOT USE JAVASCRIPT CONFIRMATION ALERT BOX)**.

## Cancel Feature
* When user tries to `leave` a page or click on `CANCEL` button, use a `DIRTY` check to notify a warning message of data loss.
* Mostly use [Are You Sure?](https://plugins.jquery.com/are-you-sure/) jQuery Plugin.
* For ex:
  1. If User modifies details on a page & Tries to leave page, Display warning notification with confirmation. Perform action based on the selection by user.
  2. If User modifies details on a page & rolls it back, Do not display any notification.

## Listing & Pagination
* Always perform `SERVER SIDE` Pagination.
* Always check sorting of each column in table listing. Make sure no warnings & JS Errors exists.

## Search Feature
* Search should also needs to perform on `SERVER SIDE`.
* Standard pagination size is `20`, this can be changed based on the requirement.
* Search needs to be performed in `all columns` of table.
* `Case Insensitive` search needs to be performed.
* Sometimes special characters needs to be ignored in search feature**(Confirmation needs to be taken for this, Which characters needs to be skipped)**.

## Sorting Feature
* Mostly by default sorting needs to be performed on `MODIFIED DATE` _(Confirmation needs to be taken for this)_.
* In case of alphabetical column, Mostly default sort order will be `ASCENDING ORDER` _(Confirmation needs to be taken for this)_.

## Validations
* In form fields, Front-end validation is must compulsory.
* Provide proper error messages of validation.
* For file upload, Mostly use FILE TYPE validation(Like, Excel, PDF, DOC file etc.).
* `High-lite` the form fields with ERROR.
* Display Asterisk(*) for the `REQUIRED` fields.
