### Users Table
|col_name| data_type| details|
|--------|----------|--------|
|id| integer| primary key, null: false|
| email |string   |null: false|
|password_digest| string| null: false|
|session_token| string| null: false|
|timestamps|
|*activated|boolean|tbd|
* basic user auth
* time permitting users will activate their accounts with email

### Messages Table
|col_name| data_type| details|
|--------|----------|--------|
|id| integer| primary key, null: false|
|content| string| null: false|
|user_id| integer| null: false, foreign_key|

* all messages will be kept in the same table
* they will be pulled from the db when workspaces/channels/dms are loaded via .includes active record method

### Channels Table
|col_name| data_type| details|
|--------|----------|--------|
|id| integer| primary key, null: false|
|name| string| null: false|
|workspace_id| integer| null: false, foreign_key|

* every channel will belong to a workspace

### DMS Table
|col_name| data_type| details|
|--------|----------|--------|
|id| integer| primary key, null: false|
|workspace_id| integer| null: false|

* every dm will belong to a workspace

### Workspaces Table
|col_name| data_type| details|
|--------|----------|--------|
|id| integer| primary key, null: false|
|name| string| null: false|
|admin_id| integer| null: false, foreign_key|

* every workspace will have a name and belong to an admin

### Channel Messages (Joins Table)
|col_name| data_type| details|
|--------|----------|--------|
|id| integer| primary key, null: false|
|channel_id| integer| null: false, foreign_key|
|message_id| integer| null: false, foreign_key|

* this will map messages to channels
### DM Messages (Joins Table)
|col_name| data_type| details|
|--------|----------|--------|
|id| integer| primary key, null: false|
|dm_id| integer| null: false, foreign_key|
|message_id| integer| null: false, foreign_key|

* this will map messages to dms - this begs the question of whether or not it will be preferable to make dms a kind of channel with a private boolean column. will revisit.

### Channel Users (Joins Table)
|col_name| data_type| details|
|--------|----------|--------|
|id| integer| primary key, null: false|
|user_id| integer| null: false, foreign_key|
|channel_id |integer |null: false, foreign_key|
|index [:channel_id, :user_id], unique: true|

* users mapped to channels, not 100% necessary as all workspace users have access to all public channels 
but perhaps useful for *So-and-so McGraw joined the chat* kinds of message notifications


###  DM Users (Joins Table)
|col_name| data_type| details|
|--------|----------|--------|
|id| integer| primary key, null: false|
|user_id| integer| null: false, foreign_key|
|dm_id |integer |null: false, foreign_key|
|index [:dm_id, :user_id], unique: true|

* maps which users are present in which dm channel

### Workspace Users (Joins Table)
|col_name| data_type| details|
|--------|----------|--------|
|id| integer| primary key, null: false|
|user_id |integer |null: false, foreign_key|
|workspace_id |integer |null: false, foreign_key|
|index [:workspace_id, :user_id], unique: true|

* maps which users have access to which workspace