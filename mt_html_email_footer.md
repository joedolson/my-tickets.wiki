
Filter the footer used for HTML email messages.

## Auto-generated Example

```php
add_filter(
   'mt_html_email_footer',
    function(
        string $footer,
        array $data
    ) {
        // Your code here.
        return $footer;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$footer` HTML footer content.
- *`array`* `$data` Email data array.

## Returns

`string` 

## Files

- [src/mt-notifications.php:748](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L748)
```php
apply_filters( 'mt_html_email_footer', $footer, $data )
```



[← All Hooks](Hooks)
