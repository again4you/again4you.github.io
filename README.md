## How to Fix issues
### 
* set NODE_OPTIONS=--openssl-legacy-provider
* starters/chronoblog/package.json
```json
"scripts": {
  "start": "cross-env NODE_OPTIONS=--openssl-legacy-provider gatsby develop",
  "build": "gatsby build",
  "clean": "gatsby clean"
},
```