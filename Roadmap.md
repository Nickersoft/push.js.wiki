This is a WIP Roadmap for the Push.js project, listed from highest priority to lowest priority.

**Incremental Fixes / Ongoing**
- [ ] Switch all tests to utilize [BrowserStack](https://www.browserstack.com) instead of Firefox
- [ ] Improve testing coverage by a lot (kind of difficult seeing half the library relies on ServiceWorkers)
- [ ] Display a custom error message if you attempt to create a mobile notification without using SSL

**Version 1.0**
- [x] Adding an `extend()` method to Push to allow for third-party plugins
- [x] Releasing a plugin for GCM that allows for server-side notifications
- [ ] Add alternatives in case no notification can be shown (flashing tab text, etc.)
- [ ] Reinvestigate IE issues and come up with a fix
- [x] Replace existing JavaScript with ES2015 JavaScript + Babel
