
Filter the column headers.

## Auto-generated Example

```php
add_filter(
   'mt_header_columns',
    function(
        {array} $headers,
        {string} $context,
        {string} $type
    ) {
        // Your code here.
        return $headers;
    },
    10,
    3
);
```

## Parameters

- *`{array}`* `$headers` Headers with labels and callbacks.
- *`{string}`* `$context` Purchases or tickets.
- *`{string}`* `$type` Display type table or csv.

## Returns

`{array}` 

## Files

- [src/mt-reports.php:215](https://github.com/joedolson/my-tickets/blob/master/src/mt-reports.php#L215)
```php
apply_filters( 'mt_header_columns', $headers, $context, $type )
```



[← All Hooks](Hooks)
