### Users Table
|col_name| data_type| details|
|--------|----------|--------|
| email, |string   |null: false|
|password_digest| string| null: false|
|session_token| string| null: false|
|timestamps|

### Messages Table
|col_name| data_type| details|
|--------|----------|--------|
|content| string| null: false|
|user_id| integer| null: false, foreign_key|

### Channels Table
|col_name| data_type| details|
|--------|----------|--------|
|name| string| null: false|
|workspace_id| integer| null: false, foreign_key|

### DMS Table
|col_name| data_type| details|
|--------|----------|--------|
|workspace_id| integer| null: false|

### Workspaces Table
|col_name| data_type| details|
|--------|----------|--------|
|name| string| null: false|
|admin_id| integer| null: false, foreign_key|

### Channel Messages (Joins Table)
|col_name| data_type| details|
|--------|----------|--------|
|channel_id| integer| null: false, foreign_key|
|message_id| integer| null: false, foreign_key|

### DM Messages (Joins Table)
|col_name| data_type| details|
|--------|----------|--------|
|dm_id| integer| null: false, foreign_key|
|message_id| integer| null: false, foreign_key|

### Channel Users (Joins Table)
|col_name| data_type| details|
|--------|----------|--------|
|user_id| integer| null: false, foreign_key|
|channel_id |integer |null: false, foreign_key|
|index [:channel_id, :user_id], unique: true|

###  DM Users (Joins Table)
|col_name| data_type| details|
|--------|----------|--------|
|user_id| integer| null: false, foreign_key|
|dm_id, |integer |null: false, foreign_key|
|index [:dm_id, :user_id], unique: true|

### Workspace Users (Joins Table)
|col_name| data_type| details|
|--------|----------|--------|
|user_id |integer |null: false, foreign_key|
|workspace_id |integer |null: false, foreign_key|
|index [:workspace_id, :user_id], unique: true|