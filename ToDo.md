# Doc Todos

A few things noted that probably need some more words:

* Samba setup
  * there's nothing that describes how Samba gets configured. There are several places where the *Samba share* is referenced.
  * see [Firmware-Updating](Firmware-Updating)
  * see [nodejs-webserver](nodejs-webserver)
* [Firmware](Firmware)
  * Strange path -- in [Updating Firmware](Firmware-Updating) there's the path `/usr/src/xillinux/xillybus-lite/demo` used in the Makefile reference.  #FixThis?  
  * NOTE: The instructions laid out in that firmware build workflow are very confusing with many out-of-context references. I don't think there's any way someone could actually build it from those instructions.
* [NodeJS Server](nodejs-webserver)
  * The reason for the node.js page? -- Write a paragraph outlining *why* someone would want to control Dexter via that script?  There's already the DDE (which presumably does *everything*), so what's the use case here?
* [DDE](DDE) 
  * "_Note that all of this is documented in the DDE help system_"
  * Link up those references
  * BUG: the iframe holding the DDE Help System (on [this page](http://hdrobotic.com/software/)) doesn't scroll, so the help there isn't very useful.
    * Note: adding a `overflow:visible;` style to the iframe fixes it in Chrome but not in Safari. `scrolling="true"` was deprecated in HTML5 so it needs to be done in CSS.