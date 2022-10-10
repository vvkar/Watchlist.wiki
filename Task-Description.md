Short description: we need to write the web API module for an existing system. in that module we have to integrate with IMDB API, so we will be able to search the films, TV Series, etc. Consider that the user management is already implemented in an existing system. New service must be scalable which means that in future we must be able to add many new features.
To do functionality:
1. ability to search film by name.
2. ability to add searched film into watchlist for the user (one of the input parameters must be UserId)
3. ability to get all of the watchlist items for the user
4. user could mark the film as watched from the watchlist
5. there must be a recuring job which fires every Sunday at 19:30. The job must check the watchlist and if there is more than 3 unwatched film, find the most rated one and send it to the user's email address as an offer (because we do not have any user in database lets send the offer to your email). The body of the email must be: name of the film, rating, poster and short description from Wikipedia. Job must not offer a film if it is set as watched and twice a month.
 
Technical requirements:
* use asp.net core web api to create a service
* use Fluent Validations for requested method models
* use MS SQL database
* use EF core, Code first, Migrations and Fluent API
* use swagger (Swashbuckle.AspNetCore, Swashbuckle.AspNetCore.SwaggerUI). Write API Annotations
* use Github as source control
* do not use Nuget package for IMDB API integration