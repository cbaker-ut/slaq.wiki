## HTML
* GET '/' => StaticPagesController#root

## API Endpoints

### Users
* GET 'api/users/:id' => UsersController#show
* POST 'api/users' => UsersController#create
* PATCH 'api/users/:id' => UsersController#update
* DELETE 'api/users/:id' => UsersController#destroy

### Session
* POST 'api/session' => SessionController#create
* DELETE 'api/session' => SessionController#destroy

### Messages
* GET 'api/messages/:id' => MessagesController#show
* POST 'api/channels/:channel_id/messages' => MessagesController#create
* PATCH 'api/channels/:channel_id/messages/:id' => MessagesController#update
* DELETE 'api/messages/:id' => MessagesController#destroy

### Workspaces
* GET 'api/workspaces/:id' => WorkspacesController#show - this will .includes() Workplace.messages, Workplace.users, current_user.channels / workplace.channels
* POST 'api/workspaces' => WorkspacesController#create - create new workplace

### Channels
* GET 'api/workspaces/:workspace_id/channels/:id
* POST 'api/workspaces/:workspace_id/channels' => ChannelsController#create - create a new channel

### DMs
* GET 'api/workspaces/:workspace_id/dms/:id => DMsController#show - get one dm
* POST 'api/workspaces/:workspace_id/dms' => DMsController#create - create a new dm
