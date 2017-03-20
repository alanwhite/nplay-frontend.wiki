We need storage for a number of things in this project, principally the list of comments. Decisions still to be made whether un-moderated comments go in a different list and move over, or it's a status of the entry. Different database technologies lend themselves to different approaches.

What we want ultimately is the data in more than one cloud, and the nature of this data means it's not the end of the world if it's not immediately synchronised.

We don't want to run our own db tech though, as we're going serverless on this whole app we don't want to spoil it by having to rum images and maintain our own db software.

So is it possible to use for example DynamoDB (or maybe even SimpleDB) in AWS, and one of the MS Azure offerings, and at an application level ship updates between them? Which direction, both? Doesn't that depend on how the app works? If it's running in AWS and storing locally to DynamoDB, and maybe a trigger on update causes some message to be sent across the 'net to a consumer on Azure that updates the local copy? What if the app's running in both locations and data gets shipped between the two? You could get the scenario that the user updates in both locations for the same visit date and time (very unlikely) and you get a duplicate key situation.

I guess if we're pursuing that route, we need firstly a reliable persistent cross cloud messaging solution, and a definition of the key of an entry that minimises likelihood of logical corruption.

Using userid and timestamp as a key pretty much works, always a chance of a duplicate but if the syncing functions detect that it should be pushed into an exceptions table for investigation.