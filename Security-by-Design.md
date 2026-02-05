CCM follows a security-by-design approach that is rooted in strict encapsulation, explicit references, and controlled resource loading.

# Encapsulation by Reference (no global access)

Component instances are never globally accessible. The only way to interact with an instance is through the JavaScript reference explicitly returned by `ccm.start()` or `ccm.instance()`.

```js
const instance = await ccm.start("./ccm.quiz.mjs", {
  questions: [ /* ... */ ]
}, document.body);

// Only this reference can access the instance
instance.start();

// ❌ Not possible:
window.instance            // undefined
document.querySelector(...) // no access to instance logic
```

Externally loaded or compromised scripts cannot “discover” or hijack running instances.