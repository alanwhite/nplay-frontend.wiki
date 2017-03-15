Welcome to the nplay-frontend wiki!

The purpose of this app, along with the nplay repository, is to serve as a playground for exploring multicloud app architectures with a server less back end.

Current thinking is to evolve this into a simple guest book app, to cover a number of features for which multicloud may prove a challenge. Of course there may be more than can be foreseen at the moment so this will evolve. At a high level the app features are anticipated to be:

- Single page app, hosted initially on a single CDN, but with a view to exploring how not to have a dependency on a single provider at some point in the future
- Single view of all feedback left, publicly viewable. This will be stored in some database technology that can span multiple cloud providers
- Ability to sign up and provide a feedback comment for moderation in a holding table. Explores how authentication can span multiple cloud providers
- Ability for a user with a moderator role to promote feedback to the public view or reject. Explores how app roles can be managed across cloud providers
- All the above need to consider the privacy and security model at all stages, least privilege for all functions etc.

Questions needing an approach:
- how to build circuit-breakers or switch to using functions deployed in different cloud providers in the front end code