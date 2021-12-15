Welcome to the npm-react-uikit wiki!

pancake-toolkit/packages/[pancake-uikit](https://github.com/pancakeswap/pancake-toolkit/tree/master/packages/pancake-uikit)  

`npm adduser`
Username: jacobhsu
Password:
Email: (this IS public) jacob.hsu.tw@gmail.com
Logged in as jacobhsu on https://registry.npmjs.org/.

`npm login`

`npm who am i` 

`npm ping`

`npm publish`

> You must sign up for private packages

這個當你的包名為@your-name/your-package時才會出現，原因是當包名以@your-name開頭時，npm publish會默認發布為私有包，但是 npm 的私有包需要付費，所以需要添加如下參數進行發布:
`npm publish --access public`

todo : `@npm-react/uikit` 命名方式 私有包(須付費) 會報錯

> You cannot publish over the previously published versions

npm publish 推版要記得package.json改版號