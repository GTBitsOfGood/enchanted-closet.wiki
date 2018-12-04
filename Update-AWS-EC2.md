Stop PM2:
* ```pm2 stop server```
* ```Pm2 delete server```

Pull and make appropriate changes:
* Stash uploaded photos first ```git stash```
* git reset --hard
* git pull
* git stash apply

Restart PM2:
* cd build/
* NODE_ENV=production pm2 start  server.js
* pm2 startup
* Run the script then run ```pm2 save```
