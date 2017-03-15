The app needs authentication, JSON web tokens seem to be a good de facto standard. Plus they're not tied to any one cloud provider and if we're looking to create a multicloud app that's "always on" it would seem logical that we can't tie ourselves to one cloud providers approach.

So we could roll our own, and maybe one day we will but for now taking the authentication challenge to a 3rd party specialist feels like a good enough approach, for now. Auth0 is the initial choice because there seems to be a good following. Of course we then need to trust that their service is at least as robust as the one we're building.

Where we're at right now is the first stages, just exploring the latest tools they provide, such as the lock.js plugin - if we can reuse as much as possible it's less for us to do. 

--
Working through the various capabilities in Serverless, AWS and Auth0, it would appear the best way to make this multicloud might be to not use the custom authoriser capability, as any work it does could be done by a reusable piece of code at the top of each back end function. This would be more portable than leveraging the custom auth piece. 

Also seems that using the lock widget for ease of coding reduces the ability to set scopes, or authorisations for a particular user. A full API implementation would allow different backend API end points to be validated by user scopes. Does seem to build more dependency on Auth0 though, perhaps we should take a minimum reuse approach from 3rd parties in case we want to swap them out.

All we'd want is if a user registers, to be able to keep a local record in our app, to grant roles and identify individual guestbook updates.

Next piece of exploratory testing is to remove the custom authoriser code to see if we can eliminate that particular cloud provider dependency in our code structure.