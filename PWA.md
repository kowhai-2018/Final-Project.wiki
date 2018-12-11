

## Live 

**Master branch** (unlinked) - auto deploy from Heroku - Waiting for final name

**PWA branch** - Test environment - Auto deploys to https://kowhai-fp.herokuapp.com/

HTTPS is being enforced by using the module `heroku-ssl-redirect` 
Resource: https://medium.com/@seunghunsunmoonlee/how-to-enforce-https-redirect-http-to-https-on-heroku-deployed-apps-a87a653ba61e

```
//SERVER.js
const sslRedirect = require(‘heroku-ssl-redirect’)
const server = express()
server.use(sslRedirect())
```



## POSTGRES DB settings (WIP)
https://gist.github.com/laurenfazah/e0b0033cdc40a313d4710cc04e654556
https://devcenter.heroku.com/articles/heroku-postgresql#provisioning-heroku-postgres
https://devcenter.heroku.com/articles/sqlite3

Commands to browse the DB:

**Connect to DB:**
`heroku pg:psql -a kowhai-fp`

**review data in table**
`select * from "tableName"`

**delete data from table**
`delete from "tableName" `


## Manifest
[MDN Manifest](https://developer.mozilla.org/en-US/docs/Web/Manifest)


current manifest:
```
{
  "name": "How You doin'?",
  "short_name": "Mood",
  "start_url": "/index.html",
  "display": "standalone",
  "orientation": "portrait", 
  "background_color": "#AEBD38",
  "description": "Journal your mental state of mind",
  "icons": [{
    "src": "images/touch/icon48.png",
    "sizes": "48x48",
    "type": "image/png"
  }, {
    "src": "images/touch/icon72.png",
    "sizes": "72x72",
    "type": "image/png"
  }, {
    "src": "images/touch/icon96.png",
    "sizes": "96x96",
    "type": "image/png"
  }, {
    "src": "images/touch/icon128.png",
    "sizes": "128x128",
    "type": "image/png"
  }, {
    "src": "images/touch/icon144.png",
    "sizes": "144x144",
    "type": "image/png"
  },{
    "src": "images/touch/icon168.png",
    "sizes": "168x168",
    "type": "image/png"
  }, {
    "src": "images/touch/icon192.png",
    "sizes": "192x192",
    "type": "image/png"
  }]
}
```
**Icons**
Multiple icons will need to be created in order to cater for multiple devices. These need to be stored in a public location.
_Handy site you can easily resize svg -> png - https://ezgif.com/_

**Troubleshooting the Manifest:**
Chrome => Inspector => Application
Also if there are any issues these will be shown in the console of the browser.


## Service Workers:

What data to cache and why

## To CLEAR the database (or any time changes are made to the tables) add the following line to Heroku start script:
```
yarn knex migrate:latest && yarn knex seed:run
```