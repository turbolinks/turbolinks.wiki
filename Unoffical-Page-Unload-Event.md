Listen for `turbolinks:before-render` to be notified just before Turbolinks replaces the `<body>` element.

You can combine this with `window.onbeforeunload` to create an unofficial `turbolinks:unload` event:

```javascript
var dispatchUnloadEvent = function() {
  var event = document.createEvent("Events");

  event.initEvent("turbolinks:unload", true, false);

  document.dispatchEvent(event);
}

document.addEventListener("beforeunload", dispatchUnloadEvent);
document.addEventListener("turbolinks:before-render", dispatchUnloadEvent);
```

Source: https://github.com/turbolinks/turbolinks/issues/146#issuecomment-234680174