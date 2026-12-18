
Filter Schema.org Event data for a ticketed post that is not a My Calendar event.

## Auto-generated Example

```php
add_filter(
   'mt_post_event_schema',
    function(
        array $schema,
        int $post_id
    ) {
        // Your code here.
        return $schema;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$schema` Event schema.
- *`int`* `$post_id` Post ID.

## Returns

`array` 

## Files

- [src/mt-schema.php:161](https://github.com/joedolson/my-tickets/blob/master/src/mt-schema.php#L161)
```php
apply_filters( 'mt_post_event_schema', $schema, $post_id )
```



[← All Hooks](Hooks)
