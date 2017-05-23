## Getting Started
_hique_ is based on a server-client architecture.
The "server" being the main manager of all worker nodes, and the worker nodes as the "client".

This allows for hique-based systems to operate regardless of the machines it is run on (multi-server setup will be discussed at a later page)

Below is an example of a basic job of the type 'testJob', which can have 5 concurrent instances running, and it's communication with the hique `Monitor` object (the "server")

1. Get the hique API module:
```javascript
var hq = require('hique');
```

2. Instantiate the server and the client:
```javascript
var monitor = new hq.Monitor(); // Create a new instance of the "server" side to manage all jobs
var worker = new hq.Worker();   // Create a new instance of the "client" side to execute all the job logic

monitor.start();                // Start the monitoring service and wait for job requests
```

3. Create a new job type and assign logic to it
```javascript
worker.process('testJob', 5, function (job, done) { 
    console.log('executed job %s with data %s', job.id, JSON.stringify(job.data));
    job.reportProgress(1, 1); // Report a 100% completion for the job execution
    done(null, job.data.test); // Finish the job without any errors and report a result containing 'job.data.test'
});
```

4. Ask the server to create 13 new jobs of the type 'testJob', and provide a callback function to handle job completion
```javascript
for (var i = 0; i < 13; i++) {
    worker.createJob('testJob', {test: i}, function (job) {
        console.log('save new job %s and data %s', job.id, JSON.stringify(job.data));
    });
}
```
5. Start the client to execute incoming jobs
```javascript
worker.start();
```

check out the [examples](https://github.com/patriceperez/hique/tree/master/examples) folder for more use cases