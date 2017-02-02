This is a WIP Roadmap for the Push.js project, listed from highest priority to lowest priority.

**Incremental Fixes / Ongoing**
- Removing Firefox as a dependency for testing and replacing it with a headless browser like PhantomJS
   - Only issue is PhantomJS doesn't seem to support the JavaScript Notifications API
- Replace existing JavaScript with ES2015 JavaScript + Babel
- Improve testing coverage by a lot (kind of difficult seeing half the library relies on ServiceWorkers)
- Display a custom error message if you attempt to create a mobile notification without using SSL

**Version 1.0**
- Adding an `extend()` method to Push to allow for third-party plugins
- Releasing a plugin for GCM that allows for server-side notifications
- Add alternatives in case no notification can be shown (flashing tab text, etc.)
- Reinvestigate IE issues and come up with a fix