
Set default report start date for initial view on reports by time.

## Auto-generated Example

```php
add_filter(
   'mt_default_report_start_date',
    function( string string ) {
        // Your code here.
        return string;
    }
);
```

## Parameters

- *`string`* `string` $modifier A date modifier string; default '-1 week'. Other variable names: `$_1_week`

## Returns

`string` 

## Files

- [src/mt-reports.php:1241](https://github.com/joedolson/my-tickets/blob/master/src/mt-reports.php#L1241)
```php
apply_filters( 'mt_default_report_start_date', '-1 week' )
```

- [src/mt-reports.php:1268](https://github.com/joedolson/my-tickets/blob/master/src/mt-reports.php#L1268)
```php
apply_filters( 'mt_default_report_start_date', '-1 week' )
```



[← All Hooks](Hooks)
