The primary challenge with using Turbolinks with a front-end framework like Vue is managing what happens when Turbolinks caches the page. When Vue mounts a component, it clobbers the element it attaches itself to. As a result, care is needed to ensure the component can be reloaded when a page is rendered from the cache.

To ensure that a Vue can be rebuilt on each `turbolinks:load` event be they a new request or a request from cache, the component needs to ensure that when it's deleted it restores the element to the pre-mount state.

[`vue-turbolinks`](https://github.com/jeffreyguenther/vue-turbolinks) provides a mixin to do just that. It provides `beforeMount` and `destroyed` functions for restoring the element to its pre-mount state:

``` javascript
function handleVueDestruction(vue) {
  document.addEventListener('turbolinks:before-render', function teardown() {
    vue.$destroy();
    document.removeEventListener('turbolinks:before-render', teardown);
  });
}

var TurbolinksAdapter = {
  beforeMount: function() {
    if (this.$el.parentNode) {
      handleVueDestruction(this);
      this.$originalEl = this.$el.outerHTML;
    }
  },
  destroyed: function() {
    this.$el.outerHTML = this.$originalEl;
  }
};
```

Import and add this mixin to your components and Turbolinks should just work.:tm:

``` javascript
import TurbolinksAdapter from 'vue-turbolinks';

document.addEventListener('turbolinks:load', () => {
  var vueapp = new Vue({
    el: "#hello",
    template: '<App/>',
    mixins: [TurbolinksAdapter],
    components: { App }
  });
});
```

This adapter is ready for use in Rails using [webpacker](https://github.com/rails/webpacker). See the [README](https://github.com/jeffreyguenther/vue-turbolinks/blob/master/LICENSE.md) for installation instructions.