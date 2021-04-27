# Hi-Bus event bus module

Hi-Bus is a new event bus module for *Typescript*, it is used *decorate* to **publish** and **subscribe** event. 

## Install

This module only work on *Typescript* now, because it use *decorate* which is supported only with *Typescript*, maybe *JavaScript* will support *Decorate* in the future.

```bash
# NPM package manager
npm install hi-bus

# Yarn package manager
yarn add hi-bus
```

## Sample

Let’s take a sample to show the power of Hi-Bus!

```javascript
// Import Hi-Bus, you can use any word instead 'HiBus'
import HiBus, {Bus, Publish, Subscribe} from ‘hi-bus'

// First we must create a class with decorate ‘@Bus'
// decorate '@Bus’ is used to collect subscribe functions
// it will not work without '@Bus’ when you subscribe message in class

@Bus
class Test {  

  // Subscribe topic “handshake” with doctorate @Subscribe
  // You only focus the function logic
  @Subscribe(“handshake”)
  handshake() {
    console.log(“Handshake”);
  }

  // when you call function ‘pulbishHandshake’
  // it will publish topic ‘handshake’ automatic
  // the function must return something to trigger publish
  // if return nothing or return void, it will not trigger publish
  @Publish(“handshake”)
  publishHandshake() {
    return {};
  }

}

const test = new Test();

test.publishHandshake();
// console output: Handshake
```





