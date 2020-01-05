**Top priority right now**:
* Login with popular services (Google, GitHub)
* Setup Astuto to send emails.
* Add a setting in user profile to enable/disable email notifications.
* A user should be able to follow a post. When following a post, a user should receive an email when a post update is published for that post.
* The system should send user an email when it gets a reply to a comment.

**Small improvements**:
* Make it possible to like a post from Roadmap.
* Checkbox in `NewCommentForm` to mark the new comments as a post update.
* After log in or log out, user should be redirected to previous page, not home page.
* Add serializers for resourcers (API endpoints should be consistent in how they return a resource: right now some controller actions return a resource with some attributes, and other controller actions the same resource but with different attributes! See, for example, `comments_controller.rb`).

**Full features**:
* Internationalization.
* Make it possible to order posts of boards by hotness, date published and most voted ever.
* In-app notifications.
* Friendly URLs for boards and posts (e.g. `/boards/feature-requests` instead of `/boards/1`)
* React navigation. Now if you filter by post status the URL does not change, so the browser back button does not work as expected.
* Add a page to setup roadmap.
* Make it possible for a user to submit posts even though it is not logged in.

**What had to be done better**:
* I think some parts of the code could be improved, in particular: `docker-entrypoint.sh`, reducers (and state management in general).
* React component for post submission has a state on his own. It should be put in Redux.

**Testing stuff**:
* Setup a testing framework for unit testing JavaScript
* Setup a testing framework for testing React components
* Improve test coverage
* Add controller tests