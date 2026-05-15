
Filter the header used for HTML email messages.

## Auto-generated Example

```php
add_filter(
   'mt_html_email_header',
    function(
        {string} $header,
        {array} $data
    ) {
        // Your code here.
        return $header;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$header` HTML header content.
- *`{array}`* `$data` Email data array.

## Returns

`{string}` 

## Files

- [src/mt-notifications.php:649](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L649)
```php
apply_filters( 'mt_html_email_header', $header, $data )
```



[← All Hooks](Hooks)
