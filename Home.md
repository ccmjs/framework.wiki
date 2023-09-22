> content is up-to-date for *ccmjs* v27.5.0

[[Click here for the German version.|Einstieg]]

# Client-side Component Model (_ccmjs_)

## Basic Principle

With the JavaScript command `ccm.start(component, config, element)`, a component (`component`) with a specific configuration (`config`) can be embedded in a web page area (`element`). The app realized by the component is then displayed with this configuration in the website area.

As soon as [ccm.js](https://ccmjs.github.io/ccm/ccm.js) is integrated into a webpage, the `ccm.start` function is available.
Here is an example of embedding a quiz app:

```html
<!DOCTYPE html>
<meta charset="UTF-8">
<body>
<script src="https://ccmjs.github.io/ccm/ccm.js"></script>
<script>
  ccm.start( 'https://ccmjs.github.io/akless-components/quiz/ccm.quiz.js', {
    feedback: true,
    questions: [
      {
        "text": "Does this example work?",
        "input": "radio",
        "answers": [
          { "text": "Yes", "correct": true },
          { "text": "No" }
        ]
      }
    ]
  }, document.body );
</script>
```

## Differentiation

[W3C Web Components](https://developer.mozilla.org/en-US/docs/Web/Web_Components) focuses on HTML and the extension of HTML elements.
The _ccmjs_ web technology focuses on [JavaScript](https://en.wikipedia.org/wiki/JavaScript) and configurability using [JSON](https://en.wikipedia.org/wiki/JavaScript_Object_Notation).
Unlike [Angular](https://angular.io/), [React](https://react.dev/) and [Vue.js](https://vuejs.org/), components can be subsequently embedded and combined in web pages at runtime.
The embedding also works multiple times in the same website without conflict in different versions and configurations.

## Dependencies

All dependent resources like [HTML](https://en.wikipedia.org/wiki/Hypertext_Markup_Language) templates and [CSS](https://en.wikipedia.org/wiki/Cascading_Style_Sheets) are interchangeable via configuration without any code change.

Here is an example of replacing the HTML template and the CSS:

```js
ccm.start( 'https://ccmjs.github.io/akless-components/quiz/ccm.quiz.js', {
  css: [ 'ccm.load', 'https://ccmjs.github.io/akless-components/quiz/resources/weblysleek-v2.css' ],
  html: [ 'ccm.load', 'https://ccmjs.github.io/akless-components/quiz/resources/templates-v3.html' ],
  // ...
}, document.body );
```
