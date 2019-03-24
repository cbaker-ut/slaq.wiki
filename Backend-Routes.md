## HTML
* GET '/' => StaticPagesController#root

## API Endpoints

### Users
* POST '/users' => UsersController#create
* PATCH '/users/:id' => UsersController#update

### Session
* POST '/session' => SessionController#create
* DELETE '/session' => SessionController#destroy

### Messages
* POST '/messages' => MessagesController#create
* PATCH '/messages/:id' => MessagesController#update
* DELETE '/messages/:id' => MessagesController#destroy

### Workspaces
* GET '/workspaces/:id' => WorkplacesController#show - this will .includes() Workplace.messages, Workplace.users, current_user.channels / workplace.channels
* POST '/workplaces' => WorkplacesController#create

### Channels
* POST '/channels' => ChannelsController#create

### DMs
* POST '/dms' => DMsController#create
