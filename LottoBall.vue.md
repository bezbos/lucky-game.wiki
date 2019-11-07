# ![vue](https://cdn4.iconfinder.com/data/icons/logos-brands-5/24/vue-dot-js-24.png) LottoBall.vue
This is a shared component that represents a lotto ball.

### Props:
`size`: Represents the size of the component. It's required. Type of `String`. Valid values are `'large'` and `'small'`.

`faded`: Represents a switch for applying faded styling. It's required. Type of `Boolean`.

`selected`: Represents a switch for applying styling. It's optional. Type of `Boolean`.

`value`: Represents the number inside the lotto ball. It's required. Type of  `Number`.


### Computed properties:
`getClasses()`: Returns a string of CSS class names based on the prop values of the component.

`getTextClass()`: Returns a string of CSS class names for the size of the text, based on the prop values of the component.

`getValue()`: Returns a formatted value of the `value` prop. Eg. 10000 => 10k, 1000 => 1k, etc.