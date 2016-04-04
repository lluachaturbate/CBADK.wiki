##FAQ

- Why can i join or leave the room multiple times in the ADK, doesn't a user have to leave before joining again?
  - No, you can't trust CB's onEnter or onLeave events.  
If for example someone joins a room on his desktop computer and then decides to open the site again from his tablet, the events you receive will have received for that user are _enter enter leave_.  
So if you decided to keep track of users inside your app you will fail.  
This is just one of many cases where the events will be off.
There is currently no way to reliably keep track of users or a usercount with the way CB's appengine works.  
That's why i decided to just let you create those events _at will_.