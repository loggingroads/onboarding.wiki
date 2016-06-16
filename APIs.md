Info on backend APIs used by this website.

# OSM-Stats 

Leaderboards and User stats/badges

https://github.com/loggingroads/osm-stats/blob/master/documentation/API.md

Examples:

* http://stats.loggingroads.org
* http://stats.loggingroads.org/hashtags
* http://stats.loggingroads.org/hashtags/logging-roads
* http://stats.loggingroads.org/users
* http://stats.loggingroads.org/users/1323363

# Tasking Manager

Logging Roads fork of the HOT OSM Tasking Manager

API Documentation: https://github.com/hotosm/osm-tasking-manager2/wiki/API

Notes:

* Terminology - they call the top level task a "project" and each grid square a "task" In most cases we are querying tasking manager "projects" Once the user is inside tasking manager the will lock a grid square to activate a TM task.
* We are in the process of updating the Logging Roads fork of tasking manager so there is a change the API will change slightly... should be resolved soon

Examples:

* Use http://tasks.loggingroads.org

# To-Fix

Logging Roads fork of the OSM to-fix project

## Get list of tasks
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


