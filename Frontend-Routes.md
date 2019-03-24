* Root
  * App
    * Route to '/signup'
    * Route to '/login'
    * Route to '/workspace/:workspace_id/messages/:channel_id    

* '/' - Splash
* '/signup' - SessionForm
* '/login' - SessionForm
* '/workspace/:workspace_id/messages/:channel_id
  * Workspace
    * NavBar
    * SideBar
      * SideBarHeader
      * ChannelLinksIndex
      * DMLinksIndex
    * Channel
      * MessagesIndex
        * Message
    * MessageInputForm
    * UserShowModal