## API Reference
### Table of Contents
- [Worker](#worker)
	- [Configuration](#configuration)
	- [Processing Jobs](#processing-jobs)
	- [Creating Jobs](#creating-jobs)
	- [Pause / Resume](#pause)
	- [Get Existing Job](#get-existing-job)
	- [Get Completed Job Result](#get-completed-job-result)
	- [Get System Status](#get-system-status)
- [Job](#job)
	- [Report Progress](#report-progress)
	- [Add Child](#add-child)
	- [Wait For Child Jobs](#wait-for-child-jobs)
- [Monitoring](#monitoring)
    - [Data Store](#data-store)
    - [Native - In Memory](#native---in-memory)
    - [Creating Your Own Data Store](#creating-your-own-data-store)

### Worker
#### Configuration
Default configuration for workers
```javascript
{
    job: {
        ttl: 5 * 60 * 1000
    },
    cleanUp: {
        active: true,
        refreshRate: 5 * 60 * 1000
    },
    refreshRate: 1000,
    monitor: {
        host: 'http://127.0.0.1',
        port: '3001'
    }
}
```

Any value can be overridden by providing a new value via the worker constructor: 
```javascript
new Worker({refreshRate: 2000})
```

Field|Description
-----|-----------
job.ttl|maximum time allowed (in milliseconds) for a job to stay active
cleanUp.active|should the cleanup process remove outdated data from the data store
cleanUp.refreshRate|interval (in milliseconds) between cleanup iterations
refreshRate|interval (in milliseconds) between job updates fetching in the data store
monitor.host|the host of the coordinating data store
monitor.port|the port the data store is listening on

#### Processing Jobs
Process a new job type
```javascript
worker.process(type, concurrency, function(job, done){
	// job logic
    done(error, result);
});
```
param|Description
-----|-----------
type|string literal representing the job type
concurrency (optional)|integer representing the amount of concurrent jobs the worker can handle simultaneously

#### Creating Jobs
Create a new job
```javascript
worker.createJob(type, data, function(job){
    //job object contains the job id as well as other meta data
});
```

param|Description
-----|-----------
type|string literal representing the job type
data| JSON object providing data to the job execution function

#### Pause
Pause the worker from handling any new work
```javascript
worker.pause();
```
#### Resume
Resume the worker to handle any new work
```javascript
worker.start();
```

#### Get Existing Job
Get an existing job from redis with its current state
```javascript
worker.getJob(type, id, function(job){
	//job object contains the job status as well as other meta data
});
```
param|Description
-----|-----------
type|string literal represnting the job type
id| integer representing the job id

#### Get Completed Job Result
Get a completed job's result
```javascript
worker.getJobResult(type, id, function(result){
	// handle result of the job
});
```
param|Description
-----|-----------
type|string literal representing the job type
id| integer representing the job id


#### Get System Stats
Get an overview of each job type and its status (active, pending, etc...)
```javascript
worker.getStats(function(stats){
	// handle system wide stats
});
```

### Job
Job functions are available within the processing function, and can be used freely inside a `worker.process()` function

#### Report Progress
Report and save the current progress of the job
```javascript
job.reportProgress(step, total);
```
param|Description
-----|-----------
step|integer representing the current step progress from the total
total|integer representing the total amount of progress steps in the job

example: `job.reportProgress(5,10)` will result in 50% progress for the job

#### Add Child
Add a child job to the current job
```javascript
job.addChild(job);
```
param|Description
-----|-----------
job|a live Job object, usually gathered from a `worker.getJob()` or `worker.createJob()` functions

#### Wait For Child Jobs
Gather data from child jobs, previously added via `job.addChild()`
```javascript
job.waitForChildren(function(){
	// handle data from children
});
```
- usually when delegating to child jobs, one would want to keep the parent alive untill all the children are done, in which case a `done()` can be called inside the `job.waitForChildren()` callbac