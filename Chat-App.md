# Chat App

Demo is available at https://stackblitz.com/edit/ngx-ui-scroll-chat-app.

## Basic scenarios

Below is the diagram of 3 basic scenarios: **connect**, **scroll** and **push**. All scenarios are considered from the **User 1** point of view. That means that along with **User 2** there could be unlimited number of other users pushing unlimited number of messages into a channel.

![Chat App  Remote - Clients](https://user-images.githubusercontent.com/4365660/84269175-85842a80-ab31-11ea-9c64-e0809ca254aa.png)

### Connect 

Client App should _connect_ to a channel and receive initial messages. This depends on the infrastructure, but the process is obviously asynchronous and the initialization of the Chat UI should not be started before the App got the result of this process. Two things are required in the result: 

 - initial set of messages (N items);
 - number of messages in storage at the moment of connect (X, total).

Note, that the size of the initial set is less than (or rarely equal to) X. For example, if there are no messages in the remote channel storage or there are, say, only 3 messages, then N could be equal to X. But if there are X = 999 messages in the remote channel storage, then it seems a good decision to send only N = 10 last messages. In this case we'll have `{ items, total: 999 }` as the result of _connect_, where items array contains last 10 messages.

### Scroll

When the Chat UI is initialized with first N messages, we may start scroll to retrieve and render more messages persisted in the remote channel storage. This is the second basic scenario which works eventually in response to user scroll. This is handled by the scroller engine, but in accordance with the API we need to implement and provide a method allowing to retrieve `count` items started from `index` position in the storage.

The diagram shows only 1 scroll event that results in requesting M items started from (X - M) position. The request will be triggered by the scroller via `datasource.get(X - M, M)` call. Basically, almost all scroll events are accomplished with internal `datasource.get` calls. We need just to implement the relationship between client App and remote channel storage to be able to get the exact portion of the data based on index-count approach.