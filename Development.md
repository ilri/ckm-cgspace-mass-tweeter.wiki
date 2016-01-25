# Development
This section of the wiki provides instruction on how to setup your system for development using the Meteor platform.

## Setup

### Git
The first piece of software to install on any "modern" development machine is Git.

> Git is a [free and open source](http://git-scm.com/about/free-and-open-source) distributed version control system designed to handle everything from small to very large projects with speed and efficiency.

To install git on your system go to the [official download](http://git-scm.com/downloads) page or consult any online documentation for your specific Operating System.

### Meteor
The second set is to install Meteor itself, on `*nix` system (OS X or Linux) simply run the following command in your terminal and you will have Meteor installed; the entire stack!

```
curl https://install.meteor.com/ | sh
```

For a Windows, you can download the [official Meteor installer](https://install.meteor.com/windows).

### IDE/Text Editor
Once you have Meteor installed, the next most important software to install is your editor/IDE. This of course is one the [most popular discussions](https://www.discovermeteor.com/blog/text-editors-meteor-development) in the Meteor community but for the purposes of being breif; I recommend the following IDE's / Editors:

* [Webstorm](http://www.jetbrains.com/webstorm): most powerful IDE for Meteor or any modern JavaScript based framework.
* [Atom](http://atom.io): A hackable test editor that is slick, highly configurable, light weight and open source; fit for different uses. My personal preference for almost anything now.
* [Sublime Text](http://www.sublimetext.com/): One of the most popular text editors in the development world, on which Atom.io is based. It's not open source and that just might be its downfall.
* [VIM](http://www.vim.org): Minimal but powerful text editor that has been around for ages.


## Packages
Meteor's packaging system allows the seamless addition of extra functionality to the already rich application building platform. The following list of packages have been used in building the system.

* [accounts-base]((https://atmospherejs.com/meteor/accounts-base): Meteor's user account system.
* [accounts-twitter]((https://atmospherejs.com/meteor/accounts-twitter): A login service for Twitter.
* [chrismbeckett:toastr]((https://atmospherejs.com/chrismbeckett/toastr): Gnome/Growl type non-blocking notifications.
* [fezvrasta:bootstrap-material-design](https://atmospherejs.com/fezvrasta:bootstrap-material-design): Bootstrap theme implementing Google's Material (Paper) Design.
* [less](https://atmospherejs.com/): A compiler build plugin for the Meteor build tool. It handles the compilation of `*.less` files to CSS.
* [fortawesome:fontawesome](https://atmospherejs.com/fontawesome/fontawesome): Scalable vector icons, customizable via CSS, Retina friendly.
* [iron:router](https://atmospherejs.com/): Routing for Meteor.
* [http](https://atmospherejs.com/): Make HTTP calls to remote servers from Meteor.
* [aldeed:http](https://atmospherejs.com/): Improves the core HTTP package.
* [useraccounts:materialize](https://atmospherejs.com/): Accounts Templates styled for Materialize CSS.
* [momentjs:moment]((https://atmospherejs.com/momentjs/moment): Parse, validate, manipulate and display dates.
* [reactive-var]((https://atmospherejs.com/meteor/reactive-var): A general purpose reactive datatype for use with tracker.
* [lablancas:twitter]((https://atmospherejs.com/lablancas/twitter): Twitter API client library for server-side meteor.
* [tmeasday:publish-counts](https://atmospherejs.com/tmeasday/publish-counts): Publish the count of a cursor, in real time.
* [alethes:pages](https://atmospherejs.com/alethes/pages): State-of-the-art, out of the box Meteor pagination.
* [raix:eventddp](https://atmospherejs.com/raix/eventddp): A server and client event package, events via ddp.
* [tsega:bootstrap3-datetimepicker](https://atmospherejs.com/tsega/bootstrap3-datetimepicker): Bootstrap themed datetime picker.
* [service-configuration](https://atmospherejs.com/meteor/service-configuration): Manage the configuration of third-party services.

## Additional Meteor Resources

* [The Official Meteor Documentation](http://docs.meteor.com/)
* [Meteor Tutorial (Blaze)](https://www.meteor.com/tutorials/blaze/creating-an-app)
* [The Meteor Guide](http://guide.meteor.com/)
* [Discover Meteor](https://www.discovermeteor.com/)
* [Atmosphere: The Meteor Package Repository](https://atmospherejs.com/)
