
Filter the footer used for HTML email messages.

## Auto-generated Example

```php
add_filter(
   'mt_html_email_footer',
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

- *`{string}`* `$header` HTML footer content.
- *`{array}`* `$data` Email data array.

## Returns

`{string}` 

## Files

- [src/mt-notifications.php:679](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L679)
```php
apply_filters( 'mt_html_email_footer', $footer, $data )
```



[← All Hooks](Hooks)
