### Users Table
* email, string, null: false
* password_digest, string, null: false
* session_token, string, null: false
* timestamps

###Messages Table
* content, string, null: false
* user_id, integer, null: false, foreign_key

###Channels Table
* name, string, null: false
* workspace_id, integer, null: false, foreign_key