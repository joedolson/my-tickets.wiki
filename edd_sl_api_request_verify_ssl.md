## Auto-generated Example

```php
add_filter(
   'edd_sl_api_request_verify_ssl',
    function(
        bool $true,
        $this
    ) {
        // Your code here.
        return $true;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$true`
- `$this`

## Files

- [src/updates/EDD_SL_Plugin_Updater.php:704](https://github.com/joedolson/my-tickets/blob/master/src/updates/EDD_SL_Plugin_Updater.php#L704)
```php
apply_filters( 'edd_sl_api_request_verify_ssl', true, $this )
```



[← All Hooks](Hooks)
