# Getting Started
The following provides a framework overview and some simple examples to help familiarize yourself with Koach.

## Components
Components are the building blocks that encapsulate the structure and complexity of your app. You can declare a component by extending the Component class and overriding the `compose()` method. The `compose()` method is where you define the "guts" of your component, either by returning a Koa-style middleware function, or by declaring a composition of subcomponents.  

The simplest component is
```js
class HelloWorld extends Component {
  compose() {
    return ctx => ctx.body = 'Hello World!'
  }
}
```
The returned middleware function would run for every request, responding with `'Hello World!'`.  

### Component Specification
In order to use a component, you'll need to give Koach a specification describing the component. Koach takes care of instantiating components behind the scenes.  
Component specifications are created with the static method `spec()`,
```js
const componentSpec = Component.spec()
```
where `Component` is your component class.

__Note__  
*Declaring a composition using concrete component instances creates tight coupling. That's why component specifications are used as an intermediate representation of components and their composition.*

To illustrate composition, we'll use our HelloWorld component above.
```js
class GreetingsApp extends Component {
  compose() {
    return HelloWorld.spec()
  }
}
```
What's happening here? The GreetingsApp component declares its composition using HelloWorld, thus HelloWorld is said to be a subcomponent of GreetingsApp.

### Passing configuration
Let's redefine our HelloWorld component to use a configured `greeting` property to create the response. We'll also redefine GreetingsApp to supply a custom greeting to HelloWorld.
```js
class HelloWorld extends Component {
  compose() {
    return ctx => ctx.body = `${this.config.greeting} World!`
  }
}

class GreetingsApp extends Component {
  compose() {
    return HelloWorld.spec({ greeting: 'Salutations' })
  }
}
```
Our app will now respond to every request with `'Salutations World!'`.

### Routing
Now let's wire it up to respond to `GET /greetings` requests using the included Router component. To do this, we could either redefine GreetingsApp or simply add another component, AppRouter.
```js
class AppRouter extends Component {
  compose() {
    return Router.spec()
      .get('/greetings', GreetingsApp.spec())
  }
}

Koach.registerComponent('App', () => AppRouter)
Koach.listen(3000)
```
Notice we registered our AppRouter component and used `Koach.listen()` to listen for incoming requests on port 3000.

### Using subcomponents
Along with configuration properties, a component's behaviour can be further customized by allowing its composition to be extended with subcomponents.

To illustrate the power of subcomponents, we'll add a App component which is composed of AppRouter and remains open for extension.
```js
class App extends Component {
  compose() {
    return Router.spec()
      .use(AppRouter.spec())
      .use(this.config.subcomponents)
  }
}
```

Later on we want to reuse our App component for a different project that also responds to `/farewell` requests.
```js
class AppV2 extends Component {
  compose() {
    return App.spec()
      .use('/farewell', Router.spec().post('/', FarewellApp.spec())
  }
}
```