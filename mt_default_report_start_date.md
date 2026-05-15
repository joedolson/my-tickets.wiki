
Set default report start date for initial view on reports by time.

## Auto-generated Example

```php
add_filter(
   'mt_default_report_start_date',
    function( string {string} ) {
        // Your code here.
        return {string};
    }
);
```

## Parameters

- *`string`* `{string}` $modifier A date modifier string; default '-1 week'. Other variable names: `$_1_week`

## Returns

`{string}` 

## Files

- [src/mt-reports.php:1092](https://github.com/joedolson/my-tickets/blob/master/src/mt-reports.php#L1092)
```php
apply_filters( 'mt_default_report_start_date', '-1 week' )
```

- [src/mt-reports.php:1118](https://github.com/joedolson/my-tickets/blob/master/src/mt-reports.php#L1118)
```php
apply_filters( 'mt_default_report_start_date', '-1 week' )
```



[← All Hooks](Hooks)
