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