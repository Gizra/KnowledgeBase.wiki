[Shutter](http://shutter-project.org/) is a useful tool to simplify screenshots, commenting on them and attaching them to github issues (for example).
It is similar to the OSX [Skitch](http://evernote.com/skitch/) app, but it is opensource and available to Ubuntu.

### **Installation**:

```
sudo add-apt-repository ppa:shutter/ppa
sudo apt-get update && sudo apt-get install shutter
```
### **Configuration**:
Out of the box, Ubuntu comes with Unity, and does not work nicely with gnome-style tools such as Shutter. In order to make it work, we need to configure it correctly.

1. Install Compiz Config Settings Manager
```
sudo aptitude install compizconfig-settings-manager
```

2. Open CompizConfig and set both gnome compatibility and d-bus on:
![](https://raw.github.com/Gizra/KnowledgeBase/master/assets/images/shutter/compiz1.png)
![](https://raw.github.com/Gizra/KnowledgeBase/master/assets/images/shutter/compiz2.png)

3. There is no simple way to import settings, so they need to be configured manually. Open Shutter, get into preferences, and set several values as seen:

![](https://raw.github.com/Gizra/KnowledgeBase/master/assets/images/shutter/shutter1.png)
![](https://raw.github.com/Gizra/KnowledgeBase/master/assets/images/shutter/shutter2.png)
