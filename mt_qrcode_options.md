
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

- [src/mt-templating.php:820](https://github.com/joedolson/my-tickets/blob/master/src/mt-templating.php#L820)
```php
apply_filters( 'mt_qrcode_options', $qrcode, $ticket_id )
```

- [src/mt-templating.php:869](https://github.com/joedolson/my-tickets/blob/master/src/mt-templating.php#L869)
```php
apply_filters( 'mt_qrcode_options', $qrcode, $receipt_id )
```



[← All Hooks](Hooks)
