> TypeScript error in react-pancakeswap-study/src/components/Toast/Toast.tsx(21,26):
Property 'mediaQueries' does not exist on type 'DefaultTheme'.

`${({ theme }) => theme.mediaQueries.sm} {`


先從 node_modules 找對應
node_modules\@pancakeswap\uikit\dist\index.cjs.js

```js
 * @see https://developer.mozilla.org/en-US/docs/Web/API/MediaQueryList
 */
var mediaQueries = (function () {
    var prevMinWidth = 0;
```

再從[pancake-uikit](https://github.com/pancakeswap/pancake-uikit) 找答案 \src\hooks\useMatchBreakpoints.ts

npm-react-uikit\src\hooks\useMatchBreakpoints.ts

```js
 * @see https://developer.mozilla.org/en-US/docs/Web/API/MediaQueryList
 */
const mediaQueries: MediaQueries = (() => {
```

src\index.ts

```js
// Hooks
export * from "./hooks";
```

src\hooks\index.ts

```js
export { default as useMatchBreakpoints } from "./useMatchBreakpoints";
```

src\hooks\useMatchBreakpoints.ts

```js
 * @see https://developer.mozilla.org/en-US/docs/Web/API/MediaQueryList
 */
const mediaQueries: MediaQueries = (() => {
```