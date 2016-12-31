This is a WIP Roadmap for the Push.js project, listed from highest priority to lowest priority.

- Fix and test ServiceWorker events so they are functioning correctly
   - This is most likely due to the absence of code that needs to be present in sw.js, however this still needs to be tested
- Adding an extend() method to Push to allow for third-party plugins (v1.0)
- Releasing a plugin for GCM that allows for server-side notifications (v1.0)
- Removing Firefox as a dependency for testing and replacing it with a headless browser like PhantomJS
   - Only issue is PhantomJS doesn't seem to support the JavaScript Notifications API
- Add alternatives in case no notification can be shown (flashing tab text, etc.) (v1.0)
- Reinvestigate IE issues and come up with a fix (v1.0)