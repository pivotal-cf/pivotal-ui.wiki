# Packaging Pivotal UI

[Pivotal UI](styleguide.pivotal.io) is a component library for [Pivotal](http://pivotal.io/) applications. It is built on [Bootstrap](http://getbootstrap.com/) and has many more components than any single app would need. You can include the entire library if you want, but the unused components increase the size of your assets and add opportunities for namespace collisions and unexpected behavior. Ideally, you would like to get only the components you want

## Loading JavaScript

The applications maintained by the Pivotal UI team all use [node](https://nodejs.org/) and [npm](https://www.npmjs.com/) to manage the assets. The client-side JavaScript is created using [Webpack](http://webpack.github.io/) (the examples should also work with [Browserify](http://browserify.org/)). The apps are all based on [React](https://facebook.github.io/react/). Here is an example usage of `Alerts` components:

First, install the component:
```sh
npm install pui-react-alerts --save
```

Next, use it in your application:
```js
var React = require('react/addons');
var SuccessAlert = require('pui-react-alerts').SuccessAlert;
var ErrorAlert = require('pui-react-alerts').ErrorAlert;

var MyComponent = React.createClass({
  propTypes: {
    success: React.PropTypes.boolean
  }
  render: function() {
    var alert;    
    if (this.props.success) {
      return (<UI.SuccessAlert withIcon>success</UI.SuccessAlert>);
    } else {
      return (<UI.ErrorAlert withIcon>error</UI.ErrorAlert>);
    }
  }
});
```


