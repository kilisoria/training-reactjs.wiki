![](http://noeticforce.com/sites/default/files/learning-react-getting-started.png)

https://facebook.github.io/react/

## Base concepts	

* No framework, UI Library, think it as the “View” of the traditional MVC.
* For default doesn't include routing, access to rest services, ID, modules, etc.
* Implementation on the browser initially but server side as well.
* DOM is slow then Reactjs gives a Virtual DOM, tree representation in JS Faster. 
* Read/ Write on the virtual DOM, it try to find efficient way to update the Browser’s DOM.
* Mixing HTML + JS (strange)
* Custom element
* JSX (JS syntax extension similar to XML) => Babel 
   1. JSXTransformer
   2. Babel-core/[v]/Browser
   3. Also it is available use directly VanillaJS
* Build-time or in-browser transform (testing/ playing).
  1. Browserify or Webpack
  2. script inline
* Components
  1. Parent/ child
  2. Reuse
* Properties by “props”
 1. Attributes, simple or JSON blob
 2. Immutable		
 3. Validation by “propTypes”
* State
 1. Mutable
* Unidirectional data flow as opposed to the two-way binding (Angularjs)
* Combine Reactjs with frameworks as Backbone.js
* Inherit in the Component  
     ![](http://blog.koalite.com/wp-content/uploads/react-info-flow.png)

### Virtual DOM

* New concept, selectively renders, least amount of DOM manipulation.
* Reactjs uses a fake DOM, in memory.
* When happen changes, it run “diffing” algorithm, later reconciliation to update the real DOM. 

### Component > Specs, Lifecycle & State
* The “render” method is the only spec required.
* Lifecycle
  1. componentWillMount
  2. componentDidMount
  3. shouldComponentUpdate
  4. componentWillUnmount
* Spects
  1. getInitialState
  2. getDefaultProps
  3. mixins
* State
  1. setState method.

## Flux

* https://facebook.github.io/flux/docs/overview.html
* It is an architecture that Facebook uses internally when working with React.
* Dispatcher library. pub/sub handlers.
* Flux => Individual components
  1. Actions
  2. Dispatcher
  3. Stores
  4. Controller Views

![] (https://cask.scotch.io/2014/10/V70cSEC.png)

## Redux

* http://redux.js.org/

## References
* [Tutorial code] (https://github.com/reactjs/react-tutorial)
* [Webpack] (https://github.com/webpack/webpack)
* [Babel] (https://babeljs.io/)

## Links
* Main
  * https://github.com/enaqx/awesome-react
  * [The react way] (https://blog.risingstack.com/the-react-way-getting-started-tutorial/)
  * [VDOM - React’s diff algorithm] (http://snip.ly/ywCe#http://calendar.perfplanet.com/2013/diff/)
* Comparatives
   * (https://www.quora.com/What-are-the-pros-and-cons-of-React-js-and-Flux-Are-they-the-future-of-front-end-development)    
   * (https://www.airpair.com/angularjs/posts/angular-vs-react-the-tie-breaker)
   * (http://www.8sph.com/blog/angular-or-react-learning-curve)
   * (http://snip.ly/7DTB#https://facebook.github.io/react/docs/jsx-in-depth.html#html-tags-vs.-react-components)
* Isomorphic
   * (http://reactjsnews.com/isomorphic-javascript-with-react-node/)
   * (https://www.smashingmagazine.com/2015/04/react-to-the-future-with-isomorphic-apps/)
   * [Examples] (https://react.rocks/tag/Isomorphic) 
* Testing
  * (https://medium.com/airbnb-engineering/enzyme-javascript-testing-utilities-for-react-a417e5e5090f#.jmch9816h)
  * (http://codeheaven.io/testing-react-components-with-enzyme/)
* Flux
 * (https://medium.com/swlh/the-case-for-flux-379b7d1982c6#.4xv4llkj0)
 * (http://pixelhunter.me/post/110248593059/flux-solutions-compared-by-example)
* Patterns
 * (http://shichuan.github.io/javascript-patterns/) 
 * (http://www.joezimjs.com/javascript/javascript-design-patterns-chain-of-responsibility/)
* Misc
 * [Emitter] (https://github.com/facebook/emitter)
 * [KeyMirrors] (https://sdgluck.github.io/2015/08/12/key-mirrors/)

## Videos

* [EggHead.io] (https://egghead.io/lessons/react-react-fundamentals-development-environment-setup?series=react-fundamentals) 
* [Introduction to React.js] (https://www.youtube.com/watch?v=XxVg_s8xAms)
* [React.js - When, Where and How to Use It] (https://www.youtube.com/watch?v=zGNQaDhg94g)
* [Thinking in Components: Building Powerful UIs in React.js] (https://www.youtube.com/watch?v=xSGuffp0o6E)
* [Virtual DOM] (https://www.youtube.com/watch?v=-DX3vJiqxm4https://www.youtube.com/watch?v=-DX3vJiqxm4)
* [React.js Conf 2016] (https://www.youtube.com/playlist?list=PLb0IAmt7-GS0M8Q95RIc2lOM6nc77q1IY)

## Code Cartoons

* [Flux] (https://code-cartoons.com/a-cartoon-guide-to-flux-6157355ab207)
* [Redux] (https://code-cartoons.com/a-cartoon-intro-to-redux-3afb775501a6#.y5po5c730)
* [Relay] (https://code-cartoons.com/a-cartoon-intro-to-facebook-s-relay-part-1-3ec1a127bca5#.1rzz3vxxi)

## Code
* https://github.com/RisingStack/react-way-getting-started

## Tools
* [Complementary tools] (https://github.com/facebook/react/wiki/Complementary-Tools)

## Check
* [From jsxtransformer to babel] (http://www.phpied.com/from-jsxtransformer-to-babel/)
* [jsxtransform out] (https://facebook.github.io/react/blog/2015/06/12/deprecating-jstransform-and-react-tools.html)

## stackoverflow
* (http://stackoverflow.com/questions/32256492/react-getting-key-prop-warning-even-though-key-is-set)
* (http://stackoverflow.com/questions/32461229/why-use-redux-over-facebook-flux)
* (http://stackoverflow.com/questions/32021763/what-could-be-the-downsides-of-using-redux-instead-of-flux/32916602#32916602)