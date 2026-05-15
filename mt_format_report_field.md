
Apply custom formatting on a custom field value in reports.

## Auto-generated Example

```php
add_filter(
   'mt_format_report_field',
    function(
        {string} $cstring,
        {string|array} $meta,
        {int} $post_id,
        {string} $name
    ) {
        // Your code here.
        return $cstring;
    },
    10,
    4
);
```

## Parameters

- *`{string}`* `$cstring` Custom value as a string.
- *`{string|array}`* `$meta` Stored meta value.
- *`{int}`* `$post_id` Post ID.
- *`{string}`* `$name` Name of custom field.

## Returns

`{string}` 

## Files

- [src/mt-reports.php:782](https://github.com/joedolson/my-tickets/blob/master/src/mt-reports.php#L782)
```php
apply_filters( 'mt_format_report_field', $cstring, get_post_meta( $payment_id, $name, true ), $payment_id, $name )
```

- [src/mt-reports.php:1218](https://github.com/joedolson/my-tickets/blob/master/src/mt-reports.php#L1218)
```php
apply_filters( 'mt_format_report_field', $cstring, get_post_meta( $post->ID, $name, true ), $post->ID, $name )
```



[← All Hooks](Hooks)
