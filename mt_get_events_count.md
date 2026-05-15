
Filter number of events to show by default in the list of current events.

## Auto-generated Example

```php
add_filter(
   'mt_get_events_count',
    function( {int} $count ) {
        // Your code here.
        return $count;
    }
);
```

## Parameters

- *`{int}`* `$count` Number of events to show.

## Returns

`{int}` 

## Files

- [src/mt-tickets.php:131](https://github.com/joedolson/my-tickets/blob/master/src/mt-tickets.php#L131)
```php
apply_filters( 'mt_get_events_count', 20 )
```



[← All Hooks](Hooks)
