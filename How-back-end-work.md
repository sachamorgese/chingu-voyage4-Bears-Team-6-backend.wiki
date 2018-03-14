Some explanations for back-end flow.

- We use Model-Controller architect for structure our back-end project:

+ models: This is where we describe our entities, include their Schema and Business logics (static and instance methods, DB action hooks)

+ controllers: This is where we handle request to return response base on request's params, body using models function

- Other folders:

+ routes: Receive request then route them to right controller to process

+ config: config of app (connect database, passport strategy)

- Flow:

+ register

+ login

+ other routes

- JWT - How it work

