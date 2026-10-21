
Filter the event title shown in the My Tickets reports dropdown.

## Auto-generated Example

```php
add_filter(
   'mt_the_title',
    function(
        string $post_title,
        WP_Post $post
    ) {
        // Your code here.
        return $post_title;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$post_title` The Post Title.
- *`WP_Post`* `$post` Post object.

## Returns

`string` 

## Files

- [src/mt-templating.php:587](https://github.com/joedolson/my-tickets/blob/master/src/mt-templating.php#L587)
```php
apply_filters( 'mt_the_title', $ticket->post_title, $ticket )
```

- [src/mt-cart.php:1004](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L1004)
```php
apply_filters( 'mt_the_title', $event_title, $event )
```

- [src/mt-reports.php:661](https://github.com/joedolson/my-tickets/blob/master/src/mt-reports.php#L661)
```php
apply_filters( 'mt_the_title', $post->post_title, $post )
```



[← All Hooks](Hooks)
