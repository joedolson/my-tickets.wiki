
Filter the event age limit applied for showing events in the reports dropdown.

## Auto-generated Example

```php
add_filter(
   'mt_reports_age_limit',
    function( {int} $timestamp ) {
        // Your code here.
        return $timestamp;
    }
);
```

## Parameters

- *`{int}`* `$timestamp` The current time minus 2 years.

## Returns

`{int}` 

## Files

- [src/mt-reports.php:616](https://github.com/joedolson/my-tickets/blob/master/src/mt-reports.php#L616)
```php
apply_filters( 'mt_reports_age_limit', mt_current_time() - ( YEAR_IN_SECONDS * 2 ) )
```



[← All Hooks](Hooks)
