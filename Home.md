# Stencil State Tunnel

This project was built to provide additional functionality to developers working with stencil
components and sharing state across components and through slots. The API was inspired by React's Context.

There are many cases within component based application development where you will want to drill state down through props to children and children's children and so on. This project was created in order to alleviate the need for pass props deep through an application's component structure.

There are 2 primary use cases where this tool makes sense.

**Building a stencil application** and need to store application state in a centralized location.

**Building a collection of components** that need to share state but have no direct 'line of sight' between the component relationships (ie most likely from using `slot`).


1. Getting started
   - Create a Tunnel
   - Create an entry point
2. Prop Consumption
   - In Render Consumer
   - Higher Order Functional Component
   - Prop Injection