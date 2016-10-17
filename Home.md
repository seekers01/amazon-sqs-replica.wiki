Welcome to the amazon-sqs-replica wiki!

<u>Functionality List:</u>

[ ] Create a User

[ ] List all Users in system.

[ ] Update basic User details.

[ ] Create and List applications (Presently pre-populated in Dao layer).

[ ] Attach apps to Users.

[ ] Create a Queue.

[ ] List all the available Queues in the system.

[ ] Update mutable Queue properties.

[ ] Subscribe specific or a list of apps to any queue.

[ ] Send messages to specific queue.

[ ] List all messages available with the system.

<u>To be done:</u>

[ ] Listing all messages, with respect to the app/user.

[ ] Adding more metadata around Queue e.g. creator information

[ ] Adding more business logic to return message functionality to make it behave exactly like Amazon-SQS.

[ ] GUI implementation to make the process less tedious and easy to use.

<u>API Endpoints:</u>

There are 4 major controller classes around 4 major entities in the system(this is based on my perspective and evaluation of the problem statement and can change based on the problem definition from some other perspective)

The system presently developed is a mere skeleton, on which we can introduce more complex business logic to implement how exactly we want to control the writing and reading from the Queue.

[ ] /user —> GET, POST, PUT

[ ] /apps —> GET, POST, PUT (Post and Put are not fully implemented as the data is pre-loaded statically in Dao layer)

[ ] /queue —> GET, POST, PUT —> Any functionality on Queue is controlled through a UID that is generated and provided during queue creation.

[ ] /queue/subscribe —> PUT call that accepts a list of app_id(components that wish to subscribe to that queue)

[ ] /msg —> GET (this needs a lot of improvement to introduce filters based on apps/users and more such metadata points.)

[ ] /msg —> POST (this posts a given message to a list of Queues(UIDs) provided in request and return an array in response that says whether message was successfully pushed on to a queue or not)

I have tried my best to keep the code very close to production level, with extensive logging and error handling at all places.
All the APIs developed are REST compliant and, they all return and accept JSON Objects.

<u>Future Scaling Prospects:</u>

[ ] Taking inspiration from Amazon SQS itself, first we need to introduce replication of Queues across multiple instances in order to be able to keep returning messages on polling calls, even when some instance is down.

[ ] We can also look for any correlation between queues and apps that frequently request messages from particular queues and place them on same machine, for faster service.

The ideal approach for any scaling activity requires identifying use-cases and bottlenecks and actions are defined accordingly.

>> There can be scenarios of a single message being consumed by multiple apps, in which case our system becomes read extensive.

— Here we can choose to implement threads whose sole purpose is to speed up the “message return” process.

>> Also it might be the case, that we actually have very distinct messages coming in most frequently and there is very less duplication in terms of consumption.

— Here we can choose to introduce parallel writing to multiple queues using dedicated threads for each of them.

This is my understanding of the system at the time-being. Please highlight any shortcomings in my approach or any significant point that I might have overlooked in the process.