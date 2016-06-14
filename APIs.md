Info on backend APIs used by this website.

# OSM-Stats 

Leaderboards and User stats/badges

## Get data for hashtags

## Get data for users

# Tasking Manager

Logging Roads fork of the HOT OSM Tasking Manager

## Get list of tasks

## Get info for task

# To-Fix

## Get list of task
List of tasks installed in to-fix

(Note: this may change, need to move it behind a reverse proxy instead of using the non standard port)

URL: http://loggingroads.org:8000/tasks

Example Response:
```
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
Completion stats for a to-fix task,

Logging Roads fork of the OSM to-fix project
