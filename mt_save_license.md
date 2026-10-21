
Return messages when saving licenses for premium add-ons.

## Auto-generated Example

```php
add_filter(
   'mt_save_license',
    function(
        string $response,
        array $post
    ) {
        // Your code here.
        return $response;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$response` Empty string by default.
- *`array`* `$post` $_POST data, unsanitized.

## Files

- [src/mt-settings.php:544](https://github.com/joedolson/my-tickets/blob/master/src/mt-settings.php#L544)
```php
apply_filters( 'mt_save_license', '', $_POST )
```



[← All Hooks](Hooks)
