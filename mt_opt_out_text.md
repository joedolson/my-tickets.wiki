## Auto-generated Example

```php
add_filter(
   'mt_opt_out_text',
    function(
        $opt_out,
        $opt_out_url,
        $event_id,
        string $bulk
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
- `$event_id` Other variable names: `$id`
- *`string`* `$bulk` Other variable names: `$single`

## Files

- [src/mt-reports.php:1374](https://github.com/joedolson/my-tickets/blob/master/src/mt-reports.php#L1374)
```php
apply_filters( 'mt_opt_out_text', $opt_out, $opt_out_url, $event_id, 'bulk' )
```

- [src/mt-cpt.php:124](https://github.com/joedolson/my-tickets/blob/master/src/mt-cpt.php#L124)
```php
apply_filters( 'mt_opt_out_text', $opt_out, $opt_out_url, $id, 'single' )
```



[← All Hooks](Hooks)
