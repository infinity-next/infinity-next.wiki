Dealing with requests in an imageboard a tricky task because the nature of the software requires boards to be bound as a first directory, immediately after the root domain.

Examples:
`infintiydev.org/b/`
`infintiydev.org/anime`
`infintiydev.org/whatever`

The imageboard with the largest number of boards is (8chan)[https://8ch.net], which has something in the area of 8,000 boards. A lot of these boards are designed with the expressed intent of breaking the server, choosing names like "`null`" or "`con`" (an illegal directory name on Windows). With Laravel, no directory is actually created on the harddrive, so we don't have to worry about banning names, but we did need to worry about where to store user account information and other tools.

The directory `/cp/` is currently the only reserved directory in the system, and it should be used to prefix all services. The following are examples of that.

* `/cp/auth/login`, for signing in with a use account
* `/cp/captcha`, the source image that displays a captcha code
* `/cp/donate`, the Stripe donation form.
* `/cp/password/reset`, a user password reset form.

Any service or request related to a post should be within the /board/ catch-all prefix, like with these examples:

* `GET` `/board/`, the index of a board
* `GET` `/board/2`, page 2 of the index of a boatd
* `PUT` `/board/thread`, thread submission
* `GET` `/board/thread/100`, thread viewing
* `PUT` `/board/thread/100`, reply submission
* `GET` `/board/file`, file request

And so on. Be aware of what controllers do what and how requests are handled. Do not frivolously reserve directories.