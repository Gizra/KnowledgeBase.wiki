### Adding a watcher

In order to work with SASS we need to add a "watcher", which will automatically compile SCSS files into CSS files.

That's how it's done using PhpStorm:

* In PhpStorm go to: File -> Settings.
* On the list, choose "File Watchers".
* Click on the green plus sign "+", and choose "SCSS".
* Replace the content of the "Arguments" field with the following code:
```
--no-cache --update $FileName$:../css/$FileNameWithoutExtension$.css
```
* Are all the other fields **empty**? If so, fill them too as shown [here](https://www.evernote.com/shard/s206/sh/a2b6cbcb-2da9-487b-9fb2-7fa517a8ffe4/090fca2aa4ed89f762cf42f239b20e8c). (This happens sometimes)
* Press "OK", then press "Apply" and "OK". 
* That's it! :)

