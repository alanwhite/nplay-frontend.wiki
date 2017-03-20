We need a solution to pass data between instances of the application running in different clouds.

Primarily this is to ensure that any updates to the guest book get propagated to other instances of the data store. We want to do this without an operational sustaining maintenance overhead, e.g. patching database or messaging servers, so we want to leverage what's already there as services or just write code ourselves.

If we write code ourselves, e.g. connect across to a listener and pass it the updates, we need an idempotent protocol to follow to ensure we don't repeat ourselves on restart or lose updates. Should be easy enough to devise and then write the code to run as functions.

Shame to have to write all that code though .... research ....