```tsx
import { Component } from '@stencil/core';
import Tunnel from './data/message'; // Import the tunnel

@Component({
  tag: 'way-down-child',
})
export class WayDownChild {
  // Define the props coming into the component
  @Prop() message: string;
  @Prop() increment: () => void;

  render() {
    return (
      <div class='app-profile'>
        <button onClick={increment}>Increment Num</button>
        <p>{message}</p>
      </div>
    );
  }
}
// Use the injectProps method to pass from the tunnel as props to the component
Tunnel.injectProps(WayDownChild, ['message', 'increment']);
```