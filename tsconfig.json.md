Plugin typescript: @rollup/plugin-typescript: 
Rollup requires that TypeScript produces ES Modules. Unfortunately your configuration specifies a "module" other than "esnext"

```js
    "lib": ["dom", "DOM.Iterable", "ESNext"],
    /* Modules */
    "module": "commonjs",    
```

Cannot find module './theme'. Did you mean to set the 'moduleResolution' option to 'node'

```js
/* Modules */
"moduleResolution": "node",  
```