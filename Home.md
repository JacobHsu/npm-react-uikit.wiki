Welcome to the npm-react-uikit wiki!

`npm login`

`npm publish`

> You must sign up for private packages

這個當你的包名為@your-name/your-package時才會出現，原因是當包名以@your-name開頭時，npm publish會默認發布為私有包，但是 npm 的私有包需要付費，所以需要添加如下參數進行發布:
`npm publish --access public`