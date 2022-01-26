DefaultTheme Type  Error

styled.d.ts

```js
import "styled-components";
import { PancakeTheme } from "./theme";

declare module "styled-components" {
  /* eslint-disable @typescript-eslint/no-empty-interface */
  export interface DefaultTheme extends PancakeTheme {}
}
```

src\theme\index.ts

DefaultTheme 的 interface 為 PancakeTheme 

```js

export interface PancakeTheme {
  // isDark: boolean;
  colors: Colors;
  mediaQueries: MediaQueries;
}
export { default as light } from "./light";
```

> 'isDark' does not exist in type 'DefaultTheme'.ts(2322)

src\theme\light.ts

```js
const lightTheme: DefaultTheme = {
  ...base,
  isDark: false,
  colors: lightColors,
};
```

