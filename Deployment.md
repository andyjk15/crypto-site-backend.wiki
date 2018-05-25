
## Deployment

For dev purposes I suggest installing Nodemon to run the app as this will restart itself automatically when there is a change.
```
npm install -g nodemon
```
To start:
```
nodemon server.js
```

To deploy this app, I suggest using PM2.
```
npm install -g pm2

pm2 start server.js
```
To show currently running processes
```
pm2 list
```
To show currently running processes and monit log output (very useful)
```
pm2 monit
```