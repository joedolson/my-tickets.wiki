
Filter the arguments used to select events shown in the reports dropdown.

## Auto-generated Example

```php
add_filter(
   'mt_select_events_args',
    function( {array} $args ) {
        // Your code here.
        return $args;
    }
);
```

## Parameters

- *`{array}`* `$args` WP_Query arguments.

## Returns

`{array}` 

## Files

- [src/mt-reports.php:581](https://github.com/joedolson/my-tickets/blob/master/src/mt-reports.php#L581)
```php
apply_filters( 'mt_select_events_args', $args )
```



[← All Hooks](Hooks)
