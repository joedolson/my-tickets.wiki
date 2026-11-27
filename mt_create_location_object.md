
Filter location objects saved with events. Expects a My Calendar structured location object.

## Auto-generated Example

```php
add_filter(
   'mt_create_location_object',
    function(
        false|object $location,
        int $location_id
    ) {
        // Your code here.
        return $location;
    },
    10,
    2
);
```

## Parameters

- *`false|object`* `$location` Replace the default location object. Default false.
- *`int`* `$location_id` ID value saved in post meta _mc_event_location.

## Files

- [src/mt-templating.php:913](https://github.com/joedolson/my-tickets/blob/master/src/mt-templating.php#L913)
```php
apply_filters( 'mt_create_location_object', false, $location_id )
```



[← All Hooks](Hooks)
