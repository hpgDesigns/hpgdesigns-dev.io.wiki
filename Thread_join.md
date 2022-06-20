## Description

Suspends execution of the calling thread until the given thread is
completed.

## Parameters

| Parameter | Data Type | Description         |
| --------- | --------- | ------------------- |
| thread    | integer   | index of the thread |

## Return Values

**void**: This function does not return anything.

## Example Call

``` edl
// demonstrates joining a thread with the calling thread
thread_join(asynchthread);
```

__NOTOC__