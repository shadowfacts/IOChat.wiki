### `message`
Fired when a client sends a message.
- `message`: The contents of the message.
- `sender`: The nickname of the user who sent the message.

### `join`
Fired when a user joins.
- `nick`: The nickname of the user who joined.

### `quit`
- `nick`: The nickname of the user who quit.

### `nick`
Fired when a user's nickname is changed.
- `oldNick`: The previous nickname.
- `newNick`: The new nickname.

### `kick`
Fired when someone kicks someone else.
- `kicker`: The person who performed the kick action.
- `kickee`: The person who was kicked.