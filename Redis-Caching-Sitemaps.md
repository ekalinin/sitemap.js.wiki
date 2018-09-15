Why create your sitemap on every request, wasting precious computing power?
You need to cache your sitemap with Redis!

* `var redis_conf = {}`
* `if(process.env.NODE_ENV) {`
*   `redis_conf.path = '/tmp/redis.sock'`
*   `redis_conf.socket_keepalive = true`
* `}`
* `else {`
*   `redis_conf.host = 'localhost'`
*   `redis_conf.port = 6379`
* `}`
* `var redis = require('redis')`
* `require('bluebird').promisifyAll(redis)`
* `redis = redis.createClient(redis_conf)`
* `// app.cache = require('express-redis-cache')({`
* `//   client: app.redis`
* `// })`
* `redis.on('connect', ret => {`
*   `console.log(app.colors.green('[PASS]') + ' Redis Loaded')`
*   `loadModels()`
* `})`
* `redis.on('error', err => {`
*   `throw 'Redis Disconnected: ' + err`
* `})`
* `redis.on('end', err => {`
*   `throw 'Redis Disconnected: ' + err`
* `})`
* `app.redis = redis`