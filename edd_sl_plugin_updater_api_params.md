
Filters the parameters sent in the API request.

## Auto-generated Example

```php
add_filter(
   'edd_sl_plugin_updater_api_params',
    function(
        array $api_params,
        array $this->api_data,
        string $this->plugin_file
    ) {
        // Your code here.
        return $api_params;
    },
    10,
    3
);
```

## Parameters

- *`array`* `$api_params` The array of data sent in the request.
- *`array`* `$this->api_data` The array of data set up in the class constructor.
- *`string`* `$this->plugin_file` The full path and filename of the file.

## Files

- [src/updates/EDD_SL_Plugin_Updater.php:604](https://github.com/joedolson/my-tickets/blob/master/src/updates/EDD_SL_Plugin_Updater.php#L604)
```php
apply_filters( 'edd_sl_plugin_updater_api_params', $api_params, $this->api_data, $this->plugin_file )
```



[← All Hooks](Hooks)
