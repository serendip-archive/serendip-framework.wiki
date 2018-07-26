# 📁 Serving static files

To serve static files such as images, CSS files, and JavaScript files

> NOTE: For best results, use CDN such as 🌐[cloudflare](https://cloudflare.com) or  reverse proxy such as  🌐[redbird](https://github.com/OptimalBits/redbird) cache to improve performance of serving static assets.


```javascript
var serendip = require('serendip');
var path = require('path');

serendip.start({

    cpuCores: 1,
    httpPort: 3000,

    //// Serving static files from  D:\ drive
    // staticPath: 'D:\\'

    // Serving from public folder
       staticPath: path.join(__dirname,'public')

}).then(() => {
    console.log('Server started!');
}).catch((e) => {
    console.error(e);
});
```