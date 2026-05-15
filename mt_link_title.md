
Filter the title used in the My Tickets shopping cart for an event.

## Auto-generated Example

```php
add_filter(
   'mt_link_title',
    function(
        {string} $post_title,
        {WP_Post} $event
    ) {
        // Your code here.
        return $post_title;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$post_title` Event post title.
- *`{WP_Post}`* `$event` Post object.

## Returns

`{string}` 

## Files

- [src/mt-cart.php:1008](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L1008)
```php
apply_filters( 'mt_link_title', $event->post_title, $event )
```



[← All Hooks](Hooks)
