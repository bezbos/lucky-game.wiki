# ![vue](https://cdn4.iconfinder.com/data/icons/logos-brands-5/24/vue-dot-js-24.png) App.vue
This is the main component of the app. It wraps all other components.

### Functions:
`makeRoutingDecision(dataType)`: Helper function. Makes Vue Router calls based on the parameter.

### Lifecycle hooks:
`created()`: Here we establish a socket connection and handle all the responses.

### Computed properties:
`getCurrentEventType()`: Returns the name of the current event type received from the socket and wraps it with parenthesis, and also makes the first letter uppercase.