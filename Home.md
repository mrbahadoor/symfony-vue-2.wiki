### 1. Installation
1. `composer require symfony/webpack-encore-bundle`
2. `npm install vue`
3. `npm install vue-router`
4. `npm install ts-loader typescript --dev`
5. `npm install vue-loader@^17.0.0 --save-dev`

### 2. Configure webpack.config.js
Add or uncomment the following:
* `.enableVueLoader()`
* `.enableTypescriptLoader()`

### 3. Create vue component
1. Create a `components` folder under assets and create an `App.vue` file in it
```
<script setup>

</script>
<template>
    <div>Vue js test</div>
</template>
<style scoped>

</style>
```

2. In twig template create a `<div id="vue-app">` under `{% block body %}` section

3. In `assets\app.js`:
```
import {createApp} from 'vue'
import App from './components/App.vue'

createApp(App).mount('#vue-app')
```

### 4. Implementation and test
Create a routed view in symfony and run `npm run watch` to test 
 