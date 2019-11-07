# ![vue](https://cdn4.iconfinder.com/data/icons/logos-brands-5/24/vue-dot-js-24.png) CountdownPage.vue
This is a view component which displays a circle progress bar, also showing the remaining time until the next round starts.

### Lifecycle hooks:
`created()`: Here we fill in the placeholder/odds values that will be displayed in the `LottoBall.vue` components.


### Computed properties:
`getDelay()`: Returns the formatted ('m:ss') remaining time.