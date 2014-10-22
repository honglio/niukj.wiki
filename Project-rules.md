These rules are not in order of importance. They are numbered simply so they can be referred to elsewhere (such as discussions on Slack).

1. Never commit to `develop` or `master`
* Never merge a Pull Request
* If you accidentally do either of the above, notify @everyone on slack and then notify @rarkins via slack message and Skype. It will need to be reverted and nobody should merge or branch from `develop` until that's done.
* Mistakes that waste your own time are bad, but mistakes that waste everyone's time are far worse.
* Minimise wasting your time by always asking for second opinions before doing anything that will take a lot of time.
* The website must be fast loading. Understand [Pagespeed](https://developers.google.com/speed/pagespeed/) concepts and try not to commit anything which slows down the user experience.
* The website must work 99.9%-100% as good on mobile. Understand [Mobile First](http://designshack.net/articles/css/mobilefirst/) and think how design should work on mobile before you decide how it works on desktop.
* Don't commit quick hacks. We don't just want to fix or implement things "any way that works". Always try to implement it in a way so that someone else won't need to rewrite it later.
* Look to solve problems with existing libraries, utilities or best practices. Don't "write your own" unless you have ruled out all off the shelf solutions. This means things like form checkers, popups, etc.
* Make sure you've merged from develop every time prior to submitting a Pull Request for review
* Pay attention to every file you commit and what has changed in those files. Don't for instance commit a file where the only thing you've done is modify white space.
* Don't Repeat Yourself. Particularly, avoid copy/pasting or lots of code which is very similar.
* Don't write any frontend UI feature (inputs, popups, modals, etc) unless you have the ability to test them on a real iOS or Android device
* Collaborate and ask others opinions as much as possible
* Don't assign issues which are too difficult for you or are outside your skillset
* Don't start work on an issue unless you know *how* you'll implement it and have had a second opinion confirm that (e.g. @rarkins or @kayoub5 but can be others too - the important thing is you're not making a bad decision all on your own)
* Don't start work on issues that will take you longer than one week from start to merge. This includes PR review and update time.
* If you have submitted a PR and received comments, be as quick as possible to make the fixes and resubmit