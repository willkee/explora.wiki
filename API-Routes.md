## Users

Users can sign up for a new account through the sign up link, which will open a modal.

* `POST /api/users`

Users can log in to an existing account through the log in link, which will open a modal.

* `POST /api/session`

A user who is currently logged in can choose to log out.

* `DELETE /api/session`

## Questions

Users can view a list of existing questions on the site.

* `GET /api/questions`

Users can post a new question to be answered by the Explora community.

* `POST /api/questions`

The owner of a question can edit their post.

* `PUT /api/questions/:questionId`

The owner of a question can delete their post.

* `DELETE /api/questions/:questionId`

## Answers

Users can view a list of answers for any existing question.

* `GET /api/questions/:questionId/answers`

Users can post a new answer to an existing question.

* `POST /api/questions/:questionId/answers`

The owner of a question can delete their post.

* `DELETE /api/answers/:answerId`

(Note: There is no option to edit an answer because it is undesirable to allow a user to edit their answer after other users have the ability to upvote said answer.)

## Upvotes

Any user (logged in or out) may view the number of upvotes for a single answer.

* `GET /api/answers/:answerId/upvotes`

A logged in user can upvote an existing answer.

* `POST /api/answers/:answerId/upvotes`

A logged in user that has upvote an answer can remove their upvote.

* `DELETE /api/upvotes/:upvoteId`
