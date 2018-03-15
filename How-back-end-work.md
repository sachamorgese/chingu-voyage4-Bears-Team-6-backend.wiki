Some explanations for back-end flow.

- We use Model-Controller architect for structure our back-end project:

+ models: This is where we describe our entities, include their Schema and Business logics (static and instance methods, DB action hooks)

+ controllers: This is where we handle request to return response base on request's params, body using models function

- Other folders:

+ routes: Receive request then route them to right controller to process

+ config: config of app (connect database, passport strategy)

- Flow:

+ register - Register user with username, email and password using Passport-local strategy. Send token to response after successful register. End-point: post - api/auth/register

+ login - Login user with email and password. Send token to response after successful login. Oauth login with facebook, google+ or twitter will be added in future. End-point: post - api/auth/local-login

+ other routes

- JWT - How it work

