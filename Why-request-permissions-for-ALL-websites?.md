Linkding-injector requests general permission for accessing data of all webpages [here](https://github.com/Fivefold/linkding-injector/blob/master/manifest.json#L230).

This is an unfortunate consequence of the permissions system for extensions. This extension uses the [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) to request search results from the configured linkding instance. Browser Extensions only allow requests to webpages it has permissions to according to the [manifest.json](https://github.com/Fivefold/linkding-injector/blob/master/manifest.json). These permissions can't be set or changed dynamically but must be set when creating the extension. Since the URL of the linkding instance can be any URL the extension needs to request permissions for all websites.

The content script (which is the only part of the extension [that can directly access website content](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Content_scripts)) is _only_ injected into the relevant search engine pages and thus can't and doesn't access any other websites or their contents. This can be verified [here](https://github.com/Fivefold/linkding-injector/blob/master/manifest.json#L20).

For technical details of the extension permissions system read [here](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/permissions).

If you dislike this, you can create your own fork and change the match patterns in the `permissions` key [here at the bottom of the file](https://github.com/Fivefold/linkding-injector/blob/master/manifest.json)

to only include the needed search engine pages as well as your linkding instance. Then the extension would be explicitly blocked from accessing anything else.