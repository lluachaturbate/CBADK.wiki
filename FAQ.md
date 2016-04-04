##FAQ
***
####Why can i join or leave the room multiple times in the ADK, doesn't a user have to leave before joining again?
No, you can't trust CB's onEnter or onLeave events.  
If for example someone joins a room on his desktop computer and then decides to open the site again on his tablet, the events you will have received for that user are _enter enter leave_.  
So if you decided to keep track of users inside your app you will fail.  
This is just one of many cases where the events will be off.
There is currently no way to reliably keep track of users or a usercount with the way CB's appengine works.  
That's why i decided to just let you create those events _at will_.  
  
***
####How can i use graphics in chat or notices?
Simply create a folder named _Images_ next to the binary.  
Textpassages like _:myimage_ will load the file _Images/myimage.jpg_. *.png and *.gif is supported as well.  
They won't be animated tho. Honestly you shouldn't put too much effort into designing your appnotices, since what you see when you open CB isn't the exact same everyone else sees. They might have different resolutions, rearranged the page itself or use a different font / fontsize.