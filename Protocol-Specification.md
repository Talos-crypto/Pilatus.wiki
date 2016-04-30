> Copied from "Crypto-Sense: Extending and Optimizing the Talos Framework"



In this Section, we give a precise protocol specification between the server and the client library. Each message is sent via HTTPS POST to the corresponding resource and the content is encoded in JavaScript Object Notation (JSON). The cloud provides the following three resources for client requests.

-   */register* for registering the client

-   */executeCmd* for executing a client API request on the cloud

-   */executeCmdOPE* for executing a client API request containing mOPE encryptions on the cloud

In the following Subsections, we describe the JSON messages for each resource in more detail.

### Register Resource

For registering a user, the client library delivers the token id of the client. If the token is valid and the registration process was successful, the cloud responds with a *success* message, else with an *error*. If the user is already registered, the cloud still responds with a *success* message.

Register Message:

| idtoken | the id token of the user to register |
|---------|--------------------------------------|

Register Response:

| result         | *success* or *error* |
|----------------|----------------------|
| msg *If error* | the error message    |

### Execute Command Resource

To perform an API request on the cloud, the client encodes the command as a JSON Object containing the name and the arguments of the command. Since each request must be authenticated, the client library adds the id token of the user to each request. If the id token is invalid, the user not yet registered or the token missing, the cloud responds with an *error* message. After successful command execution, the cloud responds with a Result message, which contains the database Result-Set of the query encoded as JSON object.

Request Message:

| idtoken      | the id token for authentication       |
|--------------|---------------------------------------|
| command      | a command object                      |
| command.cmd  | the name of the command               |
| command.args | an array of arguments for the command |

Result Response Message:

| result          | *success* or *error*                                              |
|-----------------|-------------------------------------------------------------------|
| msg *If error*  | the error message                                                 |
| data *If query* | the database query Result-Set encoded as a JSON object (row-wise) |

### mOPE Command Resource

Since mOPE requests involve multiple client interactions, the cloud encodes the interaction state as a state machine. Each state machine has a unique *session* id for identifying the client/server session. If the cloud is in the tree traversal state, it responds with a *mOPE Work Response* message containing the ciphertexts of the current node and the value that the client should compare them to. After the client has compared the values, the client responds with a *mOPE Client Work-Done Request* that indicates which path to take in the tree. After all tree traversals are processed, the cloud answers with the final result from the database query and encodes it similarly to a non-mOPE command.

mOPE Request Message:

| idtoken      | the id token for authentication       |
|--------------|---------------------------------------|
| command      | a command object                      |
| command.cmd  | the name of the command               |
| command.args | an array of arguments for the command |

mOPE Work Response:

| msgID     | the mOPE message id, identifies the type of message               |
|-----------|-------------------------------------------------------------------|
| detValue  | the value, which should be compared to by the client              |
| compareTo | an array of values, which the client should compare to *detValue* |
| sessionID | the session id that identifies the current mOPE interaction       |
| detHash   | the salt for deriving the key of the corresponding column         |

mOPE Client Work-Done Request:

| msgID |  the mOPE message id, identifies the type of message |
|--------|-------------------------------------------------------------------|
|detValue | the value, which should be compared to by the client |
|compareTo | an array of values, which the client should compare to *detValue* |
|sessionID | the session id that identifies the current mOPE interaction |
|detHash | the salt for deriving the key of the corresponding column |

mOPE Result Response:

| msgID | the mOPE message id, identifies the type of message |
|-------|-----------------------------------------------------------------|
| index | the index of the path that should be taken by the cloud |
| isEq | true if the value and the value at the index are equal, else false |
| sessionID | the session id that identifies the current mOPE interaction |

Error Response:
| msgID | the mOPE message id, identifies the type of message |
|-------|-----------------------------------------------------|
| res | the result encoded as *Result Response Message* |

<span> |l|l| </span>
msgID & the mOPE message id, identifies the type of message
res & the error encoded as *Result Response Message*
