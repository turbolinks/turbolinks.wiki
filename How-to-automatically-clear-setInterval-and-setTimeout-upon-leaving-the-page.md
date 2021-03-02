```javascript
// ADD CUSTOM BEFORE UNLOAD EVENT
// https://github.com/turbolinks/turbolinks/issues/146#issuecomment-234680174
var dispatchUnloadEvent = function() {
  var event = document.createEvent("Events");

  event.initEvent("turbolinks:unload", true, false);

  document.dispatchEvent(event);
};

document.addEventListener("beforeunload", dispatchUnloadEvent);
document.addEventListener("turbolinks:before-render", dispatchUnloadEvent);

// OVERRIDE setInterval FUNCTION SO THEY ARE CLEARED UPON LEAVING THE PAGE WITH TURBOLINKS
var setIntervalPool = [];

window.actualSetInterval= window.setInterval;

window.setInterval = function(func, interval){
  var intervalId = window.actualSetInterval(func, interval);

  setIntervalPool.push(intervalId);

  return intervalId;
};

// OVERRIDE setInterval FUNCTION SO THEY ARE CLEARED UPON LEAVING THE PAGE WITH TURBOLINKS
var setTimeoutPool = [];

window.actualSetTimeout= window.setTimeout;

window.setTimeout = function(func, delay){
  var timeoutId = window.actualSetTimeout(func, delay);

  setTimeoutPool.push(timeoutId);

  return timeoutId;
};

// CLEANUP UPON PAGE UNLOAD
document.addEventListener("turbolinks:unload", function(){
  while(intervalId = window.setIntervalPool.pop()){
    clearInterval(intervalId);
  }

  while(timeoutId = window.setTimeoutPool.pop()){
    clearTimeout(timeoutId);
  }
});
```