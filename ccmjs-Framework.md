The ccmjs framework is automatically loaded as soon as a ccmjs-based web component is integrated into a webpage. It sets an object in the namespace [window.ccm](http://localhost:63342/framework/api_docs/ccm.html) that represents the loaded ccmjs framework version and defines the Custom Element <code>\<ccm-app></code>.

Everything around _ccmjs_ is capsuled in the single global namespace <code>window.ccm</code>.

The namespace contains the latest version of _ccmjs_ that has been loaded so far within the webpage.

In the webpage a _ccmjs_ version is represented as a JavaScript object.

The object provides methods for [using components]{@tutorial usage-of-components}, [loading of resources]{@tutorial loading-of-resources} and [data management]{@tutorial data-management}.

For [backwards compatibility]{@tutorial backwards-compatibility} each _ccmjs_ version loaded on the webpage so far has its own inner namespace within <code>window.ccm</code>.

This ensures that different versions of _ccmjs_ can be used without conflict within the same webpage.
