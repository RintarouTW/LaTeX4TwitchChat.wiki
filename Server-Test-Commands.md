# Test Local Server

```bash
source .env
npm start
npm run ltest / npm test (run mocha test)
```

# Test Remote Server
```bash
source .env
npm run rtest
```

# General Usages
1. source .env
2. nodemon index.js
3. mocha or parallel tests 
  - npm test (testing with mocha)
  - node run ltest (local parallel testing - much faster)
  - node run rtest (remote parallel testing - much faster)
