When I was working on early versions of the animation code, I ended up realizing that a general-purpose plugin structure would make it relatively easier to introduce custom animations and behavior. So the plugin system was created.

## What a plugin is

In the slides.js page you will see a plugins Array defined at the top, along with a couple of plugin definitions. Hopefully the examples in the code will give you an idea of what you can do, but here are some further details.

Each plugin is just an Object with various functions of different names that the code looks for at certain points of processing. Some functions are optional; the list below indicates which ones are needed, and which ones are skipped if they do not exist.

### Plugin functions

* **canEdit** (REQUIRED) -- passed in a single layer element, this function returns a Boolean value that indicates whether or not there's markup/HTML inside the element that this particular plugin can affect. Usually this will be something like looking at *layer.getElementsByClassName()* or similar functions that inspect the contents.
* **canMulti** (REQUIRED) -- passed in a single layer element, this function returns a Boolean value that indicates whether or not the animations produced by this plugin can be fired off in parallel. Some types of animations you want to display in a linear fashion; for example, a paragraph that displays one word at a time.
* **process** (REQUIRED) -- passed in a single layer element, this function is called near the beginning of the *start()* function, and should be used to do any one-time initialization processing of the layer's contents in order to set everything up for animation. (In the case of the split-spans plugin, each word/letter is wrapped into an individual animated span tag by its process function.)
* **preCheck** (optional) -- this function is passed three arguments: a hash object with various calculated values about the current layer; the event that caused the call of this function; and the actual layer element. The function is called when the layer in question is about ready to be displayed, and gives your code a chance to start up any animations that the regular code cannot handle. The function should pass back a Boolean value that indicates whether or not your code handled the animation; if the value is false, the code assumes that the plugin has taken care of all animations, and does not process the layer any further.
* **fadeOut** (optional) -- this function is called **after** the given layer has faded out, and allows your code to reset the state of the layer, in anticipation of the next time this layer is displayed.

### Restrictions

Right now there are only two plugins implemented, so the code doesn't really take into account the possibility of even more plugins. But this may change in the future if there is motivation to add more.