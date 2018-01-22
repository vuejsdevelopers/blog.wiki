![](https://d33wubrfki0l68.cloudfront.net/a14ca859e21173479dc14cd35fb4fb0ddc47a0ba/3d75c/images/posts/render_props.jpg)

> TLDR; I show that Vue can use JSX to utilize the React pattern of a render prop. [Source code here](https://github.com/darrenjennings/vue-jsx-render-props-example)

In Vue, templates are typically how we compose/extend/mix/[open source](https://medium.com/@darrenjennings/open-sourcing-your-first-vue-component-5ef015e1f66c) our components. This is contra the experience of React developers who write most of their compiled html in JSX. 

Thanks to a similar architecture of using the [virtualDOM + createElement](https://vuejs.org/v2/guide/render-function.html#The-Virtual-DOM) API and [babel-plugin-transform-vue-js](https://github.com/vuejs/babel-plugin-transform-vue-jsx), we can write our Vue components in almost the same way we write React! (Not that we should do this for all components, but it's fun to see design patterns and utilize them).

***UPDATE**: I'm using render props in [https://github.com/educents/vue-autosuggest](https://github.com/educents/vue-autosuggest) in the renderSuggestion prop, so go check it out!*

> *Note: this article was originally posted [here on the Vue.js Developers blog](https://vuejsdevelopers.com/2018/01/15/vue-js-render-props/?jsdojo_id=gbw_rep) on 2018/01/15*

## Render props demo

For demonstration, I will use an example from [Use a Render Prop!](https://cdb.Reacttraining.com/use-a-render-prop-50de598f11ce) article by Michael Jackson.

First the SFC:

```javascript
<template>
  <div id="app">
    <Mouse :render="__render"/>
  </div>
</template>

<script>
import Mouse from "./Mouse.js";
export default {
  name: "app",
  components: {
    Mouse
  },
  methods: {
    __render({ x, y }) {
      return (
        <h1>
          The mouse position is ({x}, {y})
        </h1>
      );
    }
  }
};
</script>
<style>
* {
  margin: 0;
  height: 100%;
  width: 100%;
}
</style>
```


Here in our parent `App.vue`, the `Mouse` component will be our child component. Inside `Mouse.js` we will call our `renderProp` function callback inside the render method. I've mixed JSX inside the SFC's `methods` section as you can't use jsx inside `template`. Here's our `Mouse` component:

```javascript
const Mouse = {
  name: "Mouse",
  props: {
    render: {
      type: Function,
      required: true
    }
  },
  data() {
    return {
      x: 0,
      y: 0
    };
  },
  methods: {
    handleMouseMove(event) {
      this.x = event.clientX;
      this.y = event.clientY;
    }
  },
  render(h) {
    return (
      <div style={{ height: "100%" }} onMousemove={this.handleMouseMove}>
        {this.$props.render(this)}
      </div>
    );
  }
};

export default Mouse;
```

Yes this is a **Vue** component, not React. Compared with the React version:

```javascript
import React from 'react'
import ReactDOM from 'react-dom'
import PropTypes from 'prop-types'

// Instead of using a HOC, we can share code using a
// regular component with a render prop!
class Mouse extends React.Component {
  static propTypes = {
    render: PropTypes.func.isRequired
  }

  state = { x: 0, y: 0 }

  handleMouseMove = (event) => {
    this.setState({
      x: event.clientX,
      y: event.clientY
    })
  }

  render() {
    return (
      <div style={{ height: '100%' }} onMouseMove={this.handleMouseMove}>
        {this.props.render(this.state)}
      </div>
    )
  }
}

const App = React.createClass({
  render() {
    return (
      <div style={{ height: '100%' }}>
        <Mouse render={({ x, y }) => (
          // The render prop gives us the state we need
          // to render whatever we want here.
          <h1>The mouse position is ({x}, {y})</h1>
        )}/>
      </div>
    )
  }
})

ReactDOM.render(<App/>, document.getElementById('app'))
```

Some differences between the two:

- Vue has built in prop type validation.
- You can't inline an anonymous function that returns jsx inside a template. I've named the callback __render(A single _ before render also throws a Vue warning). You can reasonably use a simple Vue .js component as the parent to pass in an anonymous function, but alas, we're Vue developers so we can mix our templates with our JSX and be happy about it!
- We're passing back `this` (the Vue instance) instead of the React state, but utilize [destructuring](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment) all the same to pass back `x` and `y`.
- The obvious Vue differences such as components are just objects, not javascript classes, there is no "setState" as it converts it's Reactive data properties (the corollary to React's state) to getter/setters using Object.defineProperty.
- `onMouseMove` vs `onMousemove` 💣

[Check it out in codesandbox](https://codesandbox.io/embed/q9zm2j1jr9)

*Vue Render Prop*

So there you go, a fairly similar and transferable component design.

## Scoped Slots

![Evan You tweet](https://i.imgur.com/jfyegSp.png)

*Vue creator Evan You on render props.*

If you were to do "render props" with templates, a similar design would be to use scoped slots and would look something like this:

[Check it out in codesandbox](https://codesandbox.io/embed/5vxn0nzj0l)

*Vue Scoped slots are powerful when using templates.*

Some advantages to scoped slots are that:

- Custom parent-child template injection without a render function or jsx.
- You can specify default content easily. In the above example, I pass in a specified slot, that defines a custom message, but when I don't specify a slot, it will fallback to the default slot. A default slot also gives users of the component a "component api" so that you don't have to guess what you might need to render.
- Uses destructuring similar to jsx render callback
- Parent content to be rendered with child data is "inline" with the template
- You will probably never be able to inline a jsx function in your template ([https://github.com/vuejs/vue/issues/7439](https://github.com/vuejs/vue/issues/7439))

## Closing Remarks

Why would I want to use the render prop pattern or JSX? The nice thing about this is that using the render function + JSX is a closer-to-the-compiler alternative and allows fine-grain control over rendering. You won't be able to use custom directives like v-model or v-if. Render props themselves have a lot of benefits, as outlined in [this episode of Full stack radio](http://www.fullstackradio.com/79) where Adam interviews Kent C. Dodds.

If you're a Vue user, does this type of component composing surprise you? If so, I recommend going and reading the [official docs](https://vuejs.org/v2/guide/render-function.html#Basics) which actually explain JSX and render functions in greater detail.

I love that we can share design principles between frameworks. It gives me warm fuzzy feelings in a cruel, cold world that believes there is a war on frameworks. In 2018, try and find the common ground.

If you enjoyed reading this, follow me on [twitter](https://twitter.com/@darrenjennings) where my DM's are always open!

Further reading:

- Source code: [https://github.com/darrenjennings/vue-jsx-render-props-example](https://github.com/darrenjennings/vue-jsx-render-props-example)
- Official Vue documentation: [https://vuejs.org/v2/guide/render-function.html#Basics](https://vuejs.org/v2/guide/render-function.html#Basics)
- Original article on using render props and what this article's title is referencing: [https://cdb.Reacttraining.com/use-a-render-prop-50de598f11ce](https://cdb.Reacttraining.com/use-a-render-prop-50de598f11ce)
- A helpful article on similarities in frameworks converging React + Vue + Angular: [http://varun.ca/convergence/](http://varun.ca/convergence/)

> *Get the latest Vue.js articles, tutorials and cool projects in your inbox with the [Vue.js Developers Newsletter](https://vuejsdevelopers.com/newsletter/?jsdojo_id=gbw_rep)*