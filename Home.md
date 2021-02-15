### Typage statique

Un langage à typage statique est un langage (comme Java, C ou C++) avec lequel les types des variables sont connus lors de la compilation 
et doivent être spécifiés expressément par le programmeur.

### Typescript

Le TypeScript est une surcouche du Javascript (développé par Microsoft) qui rend le langage plus strict. 
Il a toutes les fonctionnalités de Javascript. Le JS étant un langage très permissif. 
Il utilise le compilateur TypeScript pour convertir le fichier TypeScript (ts) en fichier JavaScript (js).
TypeScript possède des types de données tels que String, Number, Boolean, Null, Array, Enum, Tuple et Generics.
Il n’est pas rare de s’arracher les cheveux sur des erreurs qui auraient pu être simplement évitées avec une méthode de développement 
plus rigoureuse.

Il permet de repérer les erreurs dès la compilation évitant ainsi de s’en apercevoir lors des essais, ou pire, lors de la mise en ligne.

### Différences Javascript / Typecsript

|  | Javascript | Typescript |
| --- | --- | --- |
|  |  |  |
| Type de langage | De script | Orienté objet |
| Typage | Non | Oui |
| Execution | Côté client | Côté client et serveur |
| Compilation | Interpreté | Compilé (compilateur TypeScript) |


### Frameworks utilisant Typescript

- NestJs
- Angular 

Tous les frameworks Javascript sont compatibles avec Typescript (Vue.js par exemple).


### Exemples

```ts
// There are quite a few ways to declare a function in
// JavaScript. Let's look at a function which adds two
// numbers together:

// Creates a function in global scope called addOldSchool
function addOldSchool(x, y) {
  return x + y;
}

// You can move the name of the function to a variable
// name also
const anonymousOldSchoolFunction = function (x, y) {
  return x + y;
};

// You can also use fat-arrow shorthand for a function
const addFunction = (x, y) => {
  return x + y;
};

// We're going to focus on the last one, but everything
// applies to all three formats.

// TypeScript provides additional syntax which adds to a
// function definition and offers hints on what types
// are expected by this function.
//
// Up next is the most open version of the add function, it
// says that add takes two inputs of any type: this could
// be strings, numbers or objects which you've made.

const add1 = (x: any, y: any) => {
  return x + y;
};
add1("Hello", 23);

// This is legitimate JavaScript (strings can be added
// like this for example) but isn't optimal for our function
// which we know is for numbers, so we'll convert the x and
// y to only be numbers.

const add2 = (x: number, y: number) => {
  return x + y;
};
add2(16, 23);
add2("Hello", 23);

// Great. We get an error when anything other than a number
// is passed in. If you hover over the word add2 above,
// you'll see that TypeScript describes it as:
//
//   const add2: (x: number, y: number) => number
//
// Where it has inferred that when the two inputs are
// numbers the only possible return type is a number.
// This is great, you don't have to write extra syntax.
// Let's look at what it takes to do that:

const add3 = (x: number, y: number): string => {
  return x + y;
};

// This function fails because we told TypeScript that it
// should expect a string to be returned but the function
// didn't live up to that promise.

const add4 = (x: number, y: number): number => {
  return x + y;
};

// This is a very explicit version of add2 - there are
// cases when you want to use the explicit return type
// syntax to give yourself a space to work within before
// you get started. A bit like how test-driven development
// recommends starting with a failing test, but in this case
// it's with a failing shape of a function instead.

// This example is only a primer, you can learn a lot more
// about how functions work in TypeScript in the handbook and
// inside the Functional JavaScript section of the examples:
//
// https://www.typescriptlang.org/docs/handbook/functions.html
// example:function-chaining

// And to continue our tour of JavaScript essentials,
// we'll look at how code flow affects the TypeScript types:
// example:code-flow
```



<details><summary><b>Output</b></summary>

```ts
"use strict";
// There are quite a few ways to declare a function in
// JavaScript. Let's look at a function which adds two
// numbers together:
// Creates a function in global scope called addOldSchool
function addOldSchool(x, y) {
    return x + y;
}
// You can move the name of the function to a variable
// name also
const anonymousOldSchoolFunction = function (x, y) {
    return x + y;
};
// You can also use fat-arrow shorthand for a function
const addFunction = (x, y) => {
    return x + y;
};
// We're going to focus on the last one, but everything
// applies to all three formats.
// TypeScript provides additional syntax which adds to a
// function definition and offers hints on what types
// are expected by this function.
//
// Up next is the most open version of the add function, it
// says that add takes two inputs of any type: this could
// be strings, numbers or objects which you've made.
const add1 = (x, y) => {
    return x + y;
};
add1("Hello", 23);
// This is legitimate JavaScript (strings can be added
// like this for example) but isn't optimal for our function
// which we know is for numbers, so we'll convert the x and
// y to only be numbers.
const add2 = (x, y) => {
    return x + y;
};
add2(16, 23);
add2("Hello", 23);
// Great. We get an error when anything other than a number
// is passed in. If you hover over the word add2 above,
// you'll see that TypeScript describes it as:
//
//   const add2: (x: number, y: number) => number
//
// Where it has inferred that when the two inputs are
// numbers the only possible return type is a number.
// This is great, you don't have to write extra syntax.
// Let's look at what it takes to do that:
const add3 = (x, y) => {
    return x + y;
};
// This function fails because we told TypeScript that it
// should expect a string to be returned but the function
// didn't live up to that promise.
const add4 = (x, y) => {
    return x + y;
};
// This is a very explicit version of add2 - there are
// cases when you want to use the explicit return type
// syntax to give yourself a space to work within before
// you get started. A bit like how test-driven development
// recommends starting with a failing test, but in this case
// it's with a failing shape of a function instead.
// This example is only a primer, you can learn a lot more
// about how functions work in TypeScript in the handbook and
// inside the Functional JavaScript section of the examples:
//
// https://www.typescriptlang.org/docs/handbook/functions.html
// example:function-chaining
// And to continue our tour of JavaScript essentials,
// we'll look at how code flow affects the TypeScript types:
// example:code-flow

```


</details>


<details><summary><b>Compiler Options</b></summary>

```json
{
  "compilerOptions": {
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "strictPropertyInitialization": true,
    "strictBindCallApply": true,
    "noImplicitThis": true,
    "noImplicitReturns": true,
    "alwaysStrict": true,
    "esModuleInterop": true,
    "declaration": true,
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "moduleResolution": 2,
    "target": "ES2017",
    "jsx": "React",
    "module": "ESNext"
  }
}
```


</details>

**Playground Link:** [Provided](https://www.typescriptlang.org/play?noImplicitAny=false#code/PTAEBUAsFMCdtAQ3qAjgVwJYBcGNAGbQDuoxiAngM6jYD2oAJtAMYA2yeh6Adi9pjo9QmHgFgAUCFAApRADdEAZRaxMAB2wA6UABlo2AOQ02dOgGsk2JNz4ChZSJhaQkjRjWzE6k6T3QAtgBGcJ50AOYGMLAAXJK+YADC8Ii4NPgEvPyCwqKg4aZBiGygVCx06ggsxWzQjG6MAPJsjCqQZmySmXY5Dc2tLh0AFAAeADSgFACUoADekqCg8NjosMIjoADUkwDckgC+8VJgAJp06KDVwgF08gjYMKA8iAEIdAS0j93ZDvQ2impEEFagkni88GwqD4JOUeFRrIgeEIKDd0FR+m0OgAxLL2YQAXlsP2Eowm0zmCyWBlW6y2uwOewkoLOFyuSEhDDRCAIqQAtMhYHRSFR2rAHoj6gQ6LAbN88ZJYfCGjieg5CaTJjN8QA+CkSRbLGmgDbbCiM-aM0EAdWghhQ4ToonCtAYUpYaNAv0eHCVQmgEyC6Gs0DusAoDydoMQ6nUbEw0DC7JKD3g3OlAVSVC0R2k4AolRUak0oHUgvkmGY6XcOByxVKFB42EQG2IThcDUTiFBct6zAIohrDglnoIRFgNCcjZoDlbqVo+YTUZQ0BGlX4dVAQQon0wNB7Qmzx1BAFV1E8V9Zd58EDdfZVhKGqL13teGkS8RMcKCqJRPJA54g7i0Ig5gJrQ3giDw6hBtOHyItu2ALjEO40OU6AtKCISlNgag8OEVATP4wShJ6Mp0EEABWrDYDQrbOK4FDnIYdygBmzCHgqQhKoBjAAIygOqIzIfBZLCTw5I6nqBrUmsxp0maDKSDxvFDAARAAEtAbCmKpEwAEwAMxTJaxwQE4NBXrU4Q1hmuCyAoyiqBo1hDPCuH4ZciKbng7h1KCcagShhDSqAK4vLG0AzIGl5UDwhjWBUAgZiUUpkas745KCdHtsQCDmEipBXqlTyBCE44TFCZC2tplxCKG1gPAgGwSqCCEMEIbDblhRFlVmRyKgi7h6QJoCjMhPVwKJJXEbAWq6vM+pUisskmvSEgWkpQ1DLxABs+lGYyPF6WpmnaXQumgIZxk5mAADiKTaKANr5AYSDCHAgoyq20DCPBEZ4Z6jUyuKv3TWVoJXuoiBUFQG6iDoACSHyMRc7Shp66ONWQ0r1EdSBBLc-qtUxNWw-c-7WHmBZOcWlZOSEFkIlQcRHqZiwDQ0enIWNYOTZM42lXAc287ACTWtECA4KA-4WTwY7wPU4rWN9whY14DCiNBNFIPAoITeOr4ddu6h0DDmDAgghqyYhlQiOkIuHrm5l2-kD1kucTBCPF0sKPcDDEGodkXrA+BUA2TYjI7YD6EYJhmJYc6zpeDUgWBfyMAwSss5xcKDYwBkjTz+tTfrUzIW5ToCfNlJW7SprmiZTtFbivQ8pgkLedUXJVS6LQQAuhbOZ8c5fqZIrnH3K5rgi2HuS63lLTSG7Ra++7iKZjAVnF1hxix6Bnn8SsloKAS7tAHEwlxecACyF0JIsl4Ls0CzNVdSYvK3yQ3N1mVeV74KGbcU84wsClo+Z8cEhqgF5NeFAnBQTVFhrRGAwgUZkERA1TksNXzAOcFLWu85KjfnDs2ee1kWIo3HFpOCpQoYsD9tjWAlhiA4EnN5VK0BiYXEiNYeEyBcCMB0AAQU3FLAKCB2ikDSNgXkjA1B3GEMwO4ph1CvEbKCeA5QAhqI8NhfhlcWEPFlIgduldpEBiDJBIKiDOGmRwMYMgrDjGmIBiKaMbwaFr0gvCaAgEL5NxoGFAIEUXZGxsKWTArxYDu1ZF5WoyBQamGsDcXWpkgTnGsJIjKXFGGWDyFTaAg9ix5Cxv+HgjACYWDeowCGcIKzkwQCqYkdY5CKCKbw6iECcEjHCrUZmYtTKQGwNgdQzMQDEAmVoG2CYabYA4HhLQ0pwjAAziwKgwAykVPjsANeWYhkBE6KZIJEUYhr15C4ExPBIxMlMkI8p89YQCH8G8dK9B0ovlaY5IswYYY-QEMUAiWVqolFMFUucWTyjMEIKYUgiBRzUT-AgAp7TCEJhZtIY5tQYiQugLyAgMKgA)
      