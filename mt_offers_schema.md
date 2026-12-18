
Filter the Schema.org Offer data for a ticketed post.

## Auto-generated Example

```php
add_filter(
   'mt_offers_schema',
    function(
        array $offers,
        int $post_id
    ) {
        // Your code here.
        return $offers;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$offers` Array of Offer schema objects.
- *`int`* `$post_id` Post ID.

## Returns

`array` 

## Files

- [src/mt-schema.php:71](https://github.com/joedolson/my-tickets/blob/master/src/mt-schema.php#L71)
```php
apply_filters( 'mt_offers_schema', $offers, $post_id )
```



[← All Hooks](Hooks)
