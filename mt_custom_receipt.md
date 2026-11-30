
Filter for adding custom content to the receipt.

## Auto-generated Example

```php
add_filter(
   'mt_custom_receipt',
    function(
        string $content,
        int $receipt_id
    ) {
        // Your code here.
        return $content;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$content` The default content (empty).
- *`int`* `$receipt_id` The ID of the receipt.

## Files

- [src/templates/receipt.php:177](https://github.com/joedolson/my-tickets/blob/master/src/templates/receipt.php#L177)
```php
apply_filters( 'mt_custom_receipt', '', mt_get_receipt_id() )
```



[← All Hooks](Hooks)
