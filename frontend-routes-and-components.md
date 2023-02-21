### Frontend Routes
### When logged out 
+ `/`
  + `SplashContent`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`

### When logged in
+ `/`
  + `TopNav`
    + `SearchBar`
    + `UserInfo`
  + `SideNav`
    + `ChannelIndex`
      + `ChannelInfo`
    + `DirectMessageIndex`
      + `DirectMessageInfo`
+ `/message/:id`
  + `MessageIndex`
    + `MessageHeader`
    + `MessageInfo`
+ `/channel/:id`
  + `ChannelIndex`
    + `ChannelHeader`
    + `ChannelInfo`