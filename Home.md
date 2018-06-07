This project was built to provide additional functionality to developers working with stencil
components and sharing state across components and through slots. The API was inspired by React's Context.

There are many cases within component based application development where you will want to drill state down through props to children and children's children and so on. This project was created in order to alleviate the need for pass props deep through an application's component structure.

There are 2 primary use cases where this tool makes sense.

**Building a stencil application** and need to store application state in a centralized location.

**Building a collection of components** that need to share state but have no direct 'line of sight' between the component relationships (ie most likely from using `slot`).


- [Getting started](Getting-started)
   1. [Create a Tunnel.](Getting-started#1-create-a-tunnel)
   2. [Pass state to the Tunnel's Provider Component.](Getting-started#2-pass-state-to-the-tunnls-provider-component)
   3. [Place your state consumption points.](Getting-started#3-place-your-state-consumption-points)

- API Documentation
   - [createProviderConsumer](createProviderConsumer)
   - [Provider Component](Provider-Component)
   - [Consumer Component](Consumer-Component)