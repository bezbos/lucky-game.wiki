# ![vue](https://cdn4.iconfinder.com/data/icons/logos-brands-5/24/vue-dot-js-24.png) GameFooter.vue
This is a shared component that represents the footer used on `App.vue` only when `GameScreen.vue` is displayed. Displays 'over under' which represents the sum of first five drawn balls and, in the bottom right it tracks the number of even/odd drawn ball numbers.

### Computed properties:
`getOverUnder()`: Returns the `overUnder` value from Vuex store.

`getEvenNumbersCount()`: Returns the `evenNumbersCount` value from Vuex store.

`getOddNumbersCount()`: Returns the `oddNumbersCount` value from Vuex store.