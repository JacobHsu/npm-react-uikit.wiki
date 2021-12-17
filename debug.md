import { ResetCSS } from 'npm-react-uikit'
Cannot find module 'npm-react-uikit' or its corresponding type declarations.ts(2307)

npm-react-uikit\package.json

```js  
 "name": "npm-react-uikit",
 "types": "dist/index.d.ts", //<-ans?
```

react-pancakeswap-study\package.json  

```
  "name": "react-pancakeswap-study",
  "dependencies": {
    "@types/styled-components": "^5.1.7",
    "@pancakeswap/uikit": "^0.55.0",
    "styled-components": "^5.3.0",
```

./src/App.tsx
> Module not found: Can't resolve 'npm-react-uikit'

```js
  "main": "dist/index.cjs.js", //<-ans
  "module": "dist/index.esm.js",
  "types": "dist/index.d.ts",
```


