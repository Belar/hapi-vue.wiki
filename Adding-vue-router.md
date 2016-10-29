Adding [vue-router](https://github.com/vuejs/vue-router) is very easy, but requires a few adjustments to have everything working flawlessly.

First of all, install vue-router and h2o2 (Hapi proxy plugin):

```
npm install --save vue-router h2o2
```

#### Front-end

Everything you need to integrate vue-router on the client side can be found in [vue-router documentation](https://router.vuejs.org/en/index.html). If you have never used vue-router before, start small with [basic usage](https://router.vuejs.org/en/essentials/getting-started.html) and build upon that.

On client side, you need to add view "embed" and associated Vue instance that router will be working in. Think of current `App.vue` as a view template, which will be called by the router and inserted into `<router-view>` "embed".

```
// build/index_dev.html

<div id="app">
  <router-view></router-view>
</div>
```

In the `main.js` file, define router - as explained in the documentation mentioned above. Here is an example for initial Hapi Vue setup:

```
// clinet/main.js 

import VueRouter from 'vue-router';

Vue.use(VueRouter, 'localhost:3000');

import App from './App.vue';

const routes = [{
  path: '/',
  component: App
}];

const router = new VueRouter({
  mode: 'history',
  routes: routes
});

const vueApp = new Vue({
  router
}).$mount('#app');
```

Client side is ready and will work, however it can do better with a little tweak on the server.

#### Back-end

In production, all routes (unless specified higher, like `/assets/{filename*}`) go through wildcard defined in `app.js` and are served via vue-router by `index.html`. In development however, you don't use the file ( or at least shouldn't).

In environment different than production, webpack is serving build from memory, based on settings provided in config. That's why when you try to enter application from location different than `http://localhost:4000/` it will report `404` - nothing served from memory, `index.html` file not available (unless compiled, but then any changes require a manual refresh).

To change that, use installed earlier Hapi proxy plugin - `h2o2`, which will proxy traffic in development and allow different entry points.

First of all, add proxy plugin:

```
// app.js

const h2o2 = require('h2o2');
```

Then replace original, wildcard route, which is only serving `index.html`,

```
// app.js

    server.route({
      method: 'GET',
      path: '/{path*}',
      handler: function (request, reply) {
        reply.file('./public/index.html');
      }
    });
```

to new option, that will proxy requests:
```
// app.js

  if (process.env.NODE_ENV !== 'production') {
    server.route({
      method: 'GET',
      path: '/{path*}',
      handler: {
        proxy: {
          uri: 'http://localhost:3000/'
        }
      }
    });
  } else {
    server.route({
      method: 'GET',
      path: '/{path*}',
      handler: function (request, reply) {
        reply.file('./public/index.html');
      }
    });
  }

```

That's it, you are ready to go!