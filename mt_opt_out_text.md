## Auto-generated Example

```php
add_filter(
   'mt_opt_out_text',
    function(
        $opt_out,
        $opt_out_url,
        $id,
        string $single
    ) {
        // Your code here.
        return $opt_out;
    },
    10,
    4
);
```

## Parameters

- `$opt_out`
- `$opt_out_url`
- `$id` Other variable names: `$event_id`
- *`string`* `$single` Other variable names: `$bulk`

## Files

- [src/mt-cpt.php:124](https://github.com/joedolson/my-tickets/blob/master/src/mt-cpt.php#L124)
```php
apply_filters( 'mt_opt_out_text', $opt_out, $opt_out_url, $id, 'single' )
```

- [src/mt-reports.php:1474](https://github.com/joedolson/my-tickets/blob/master/src/mt-reports.php#L1474)
```php
apply_filters( 'mt_opt_out_text', $opt_out, $opt_out_url, $event_id, 'bulk' )
```



[← All Hooks](Hooks)
