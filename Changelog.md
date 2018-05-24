## v0.2
### Chores
* Rename Stack to Course.
### Efficiency
* Reduce n+1 queries.
* Remove any database queries from view.
### Errors
* Setup error logging to receive email and text on production.
### Feature
* Automatically assign courses to user upon signup.
* Send welcome email upon signup.
### Handlers
* Implement completion handler.
### Maintainability
* Pull out partials in views.
### Testing
* Test all Stripe interactions ensuring database in synchronized with Stripe through transactions.
  * Stripe default card ensured.
  * Stripe deleted and added cards ensured.
* Test views to ensure admin functionality isn't visible to non-admins.