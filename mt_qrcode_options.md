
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

- [src/mt-templating.php:822](https://github.com/joedolson/my-tickets/blob/master/src/mt-templating.php#L822)
```php
apply_filters( 'mt_qrcode_options', $qrcode, $ticket_id )
```

- [src/mt-templating.php:871](https://github.com/joedolson/my-tickets/blob/master/src/mt-templating.php#L871)
```php
apply_filters( 'mt_qrcode_options', $qrcode, $receipt_id )
```



[← All Hooks](Hooks)
