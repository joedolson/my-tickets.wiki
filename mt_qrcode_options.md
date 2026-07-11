
Filter QRCode configuration options passed to QROptions. See https://github.com/chillerlan/php-qrcode/wiki/Advanced-usage.

## Auto-generated Example

```php
add_filter(
   'mt_qrcode_options',
    function(
        array $qrcode,
        string $ticket_id
    ) {
        // Your code here.
        return $qrcode;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$qrcode` Array of configuration options.
- *`string`* `$ticket_id` ID of the current ticket.

## Returns

`array` 

## Files

- [src/mt-templating.php:817](https://github.com/joedolson/my-tickets/blob/master/src/mt-templating.php#L817)
```php
apply_filters( 'mt_qrcode_options', $qrcode, $ticket_id )
```

- [src/mt-templating.php:866](https://github.com/joedolson/my-tickets/blob/master/src/mt-templating.php#L866)
```php
apply_filters( 'mt_qrcode_options', $qrcode, $receipt_id )
```



[← All Hooks](Hooks)
