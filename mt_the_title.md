
Filter the event title shown in the My Tickets reports dropdown.

## Auto-generated Example

```php
add_filter(
   'mt_the_title',
    function(
        {string} $post_title,
        {WP_Post} $post
    ) {
        // Your code here.
        return $post_title;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$post_title` The Post Title.
- *`{WP_Post}`* `$post` Post object.

## Returns

`{string}` 

## Files

- [src/mt-templating.php:573](https://github.com/joedolson/my-tickets/blob/master/src/mt-templating.php#L573)
```php
apply_filters( 'mt_the_title', $ticket->post_title, $ticket )
```

- [src/mt-reports.php:635](https://github.com/joedolson/my-tickets/blob/master/src/mt-reports.php#L635)
```php
apply_filters( 'mt_the_title', $post->post_title, $post )
```

- [src/mt-cart.php:938](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L938)
```php
apply_filters( 'mt_the_title', $event_title, $event )
```



[← All Hooks](Hooks)
