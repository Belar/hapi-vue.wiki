This guide will help you add and structure Vuex store in Hapi Vue - based on [Vuex modules](https://vuex.vuejs.org/en/modules.html) and [officially suggested application structure.](https://vuex.vuejs.org/en/structure.html)

#### Installation

Vuex is available as an npm package, so all you need to do is:

```
npm install vuex --save
```

#### Basic setup

If you are looking for a bare-bones Vuex setup, check the documentation - it covers [installation](https://vuex.vuejs.org/en/installation.html) and has [simple store example.](https://vuex.vuejs.org/en/getting-started.html)

#### Modular structure

Vuex allows you to split store into modules (e.g. by feature), which prevent it from growing into a large blob of state variables, mutations, actions and getters, making store more maintainable. They [modules] can also be nested and namespaced - more about modules, [in the docs.](https://vuex.vuejs.org/en/modules.html)  

#### Folder structure

To your `client` directory, add `store/` containing `modules/` and `index.js` file. `Client` structure should then look like this: 

```
- store
-- modules
-- index.js
- App.vue
- main.js
```

Inside `modules` goes every chunk of store, with its "own" state, getters, mutations and actions. For example, `counter.js`:

```
const state = {
  count: 0
}
const getters = {
  currentCount: (state) => {
    return state.count
  }
}
const mutations = {
  increment (state) {
    state.count++
  }
}
export default {
state,
mutations,
getters
}
```

It's not required to use all store elements, just like in the example above there is no `actions` object. 

#### Pack modules

`index.js` you added to the `store` is where all modules will be put together under Vuex store and added to Vue.

```
import Vue from 'vue';
import Vuex from 'vuex';
import counter from './modules/counter';

Vue.use(Vuex);

export default new Vuex.Store({
  modules: {
    counter
  },
  strict: process.env.NODE_ENV !== 'production'
});

```

Finally, add `store` to Vue root instance via the app's entry file (for Hapi Vue it's `client/main.js`) .

```
/* eslint-disable*/

import Vue from 'vue'
import App from './App.vue'
import VueResource from 'vue-resource'
import store from './store' // Vuex based store

Vue.use(VueResource) // Web requests, Vue plugin

new Vue({
  el: '#app',
  components: {
    App
  },
  store
})
```

Note: You can also have global section of a store (getters, actions etc.), check [this example.](https://github.com/vuejs/vuex/blob/dev/examples/shopping-cart/store/index.js) 