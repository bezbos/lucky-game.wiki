# ![vue](https://cdn4.iconfinder.com/data/icons/logos-brands-5/24/vue-dot-js-24.png) GameScreen.vue
This is a view component which displays the current game state.

### Lifecycle hooks:
`created()`: Here we fill in the placeholder/odds values that will be displayed in the `LottoBall.vue` components.


### Components:
`LottoBall`: We represent the odds and ball values using this component.


### Data:
`column1`, 
`column2`, 
`column3`, 
`row`, 
`column4`, 
`column5`, 
`column6`, 
`bigBall`: All of these are data backing fields that are filled when the `created()` lifecycle hook is called.

### Computed properties:
`getBigBall()`: Returns the last drawn ball value from the Vuex store. If the value is null or undefined, we return `0`;