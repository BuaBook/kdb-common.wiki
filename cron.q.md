# Job Scheduler

This library provides [cron](https://en.wikipedia.org/wiki/Cron)-like functionality within a specific kdb process. Functions can be executed in one of the following modes:

* Execute once at a specific time
* Execute repeatedly every interval forever
* Execute repeatedly every interval until a specified time

The library uses the built in `.z.ts` timer functionality to work.

## Adding Jobs

A "job" is a kdb function that should be run at the specified time. Arguments can be supplied to pass into the function at run time if required. If no arguments are required, generic null (`::`) should be passed as the arguments.

The functions to add a job are listed below. All return the cron job ID for reference.

* `.cron.addRunOnceJob`: Run the specified function *once* at the specified time
* `.cron.addRepeatForeverJob`: Run the specified function from the start time at every interval forever (unless explicitly removed from the cron system)
* `.cron.addRepeatUntilTimeJob`: Run the specified function from the start time at every interval until the specified end time

Note that repeat intervals are specified as Timespans. The function `.convert.msToTimespan` can be useful if you want to define intervals in milliseconds in your code.

## Checking Defined Jobs

All the jobs added to the cron system are stored within `.cron.jobs`. By default when the cron system is initialised, a default status clear job is added to run once per day.

The `nextRunTime` column informs you when the job will next run. If this field is set to `0Wp`, the job will not run again.

## Checking Job Run Status

After each job is executed, the result is stored within the `.cron.status` table. Repeat jobs will log each time it is executed.

Logging can be enabled and disabled by updating the `.cron.cfg.logStatus` boolean as required.

Any jobs that fail to execute will be logged to the console and the "success" column of `.cron.status` will be set to false.

### Cron Error Example

```q
q) .jas.error:{ 1+`a }
/ Run function forever from now every 10 seconds
q) .cron.addRepeatForeverJob[`.jas.error;::;.time.now[];.convert.msToTimespan 10*1000]
3
q) Cron job failed to execute [ Job ID: 3 ]. Error - type
Cron job failed to execute [ Job ID: 3 ]. Error - type
```

Also checking `.cron.status`:

```q
q)select from .cron.status where id = 3
id func       expectedStartTime             startTime                     runTime              success result
-------------------------------------------------------------------------------------------------------------
3  .jas.error 2017.03.29D13:52:22.647264000 2017.03.29D13:52:22.683061000 0D00:00:00.000000000 0       "type"
3  .jas.error 2017.03.29D13:52:32.647264000 2017.03.29D13:52:32.683102000 0D00:00:00.000000000 0       "type"
```

## Cancelling Jobs

If you wish to cancel a job at any point, use `.cron.cancelJob` with the job ID. This will not remove the job from `.cron.jobs` but will update `nextRunTime` so the job never runs.