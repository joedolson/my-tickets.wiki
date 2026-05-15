
Filter location objects saved with events. Expects a My Calendar structured location object.

## Auto-generated Example

```php
add_filter(
   'mt_create_location_object',
    function(
        {false} $location,
        {int} $location_id
    ) {
        // Your code here.
        return $location;
    },
    10,
    2
);
```

## Parameters

- *`{false}`* `$location` Default location object.
- *`{int}`* `$location_id` ID value saved in post meta _mc_event_location.

## Returns

`{object|false}` 

## Files

- [src/mt-templating.php:898](https://github.com/joedolson/my-tickets/blob/master/src/mt-templating.php#L898)
```php
apply_filters( 'mt_create_location_object', false, $location_id )
```



[← All Hooks](Hooks)
