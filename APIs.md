Info on backend APIs used by this website.

# OSM-Stats 

Leaderboards and User stats/badges

https://github.com/loggingroads/osm-stats/blob/master/documentation/API.md

Examples:

* http://stats.loggingroads.org
* http://stats.loggingroads.org/hashtags
* http://stats.loggingroads.org/hashtags/logging-roads
* http://stats.loggingroads.org/users
* http://stats.loggingroads.org/users/kriscarle

# Tasking Manager

Logging Roads fork of the HOT OSM Tasking Manager

## Get list of tasks

## Get info for tasks

# To-Fix

Logging Roads fork of the OSM to-fix project

## Get list of task
List of tasks installed in to-fix

(Note: this may change, need to move it behind a reverse proxy instead of using the non standard port)

URL: http://loggingroads.org:8000/tasks

Example Response:

```json
{
  data: [
  {
    task: "loggingroadstartdates",
    attributes: {
      owner: "[null]",
      title: "",
      updated: "1443828633",
      description: ""
    }
  }
  ]
}
```

## Get stats for task
Completion stats for a to-fix task

### Totals

URL: http://loggingroads.org:8000/count/loggingroadstartdates

### Summary for date range

URL: http://loggingroads.org:8000/track_stats/loggingroadstartdates/from:2015-10-03/to:2016-06-14


