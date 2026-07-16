
Filter the event title as shown on tickets.

## Auto-generated Example

```php
add_filter(
   'mt_the_title',
    function(
        string $post_title,
        object $ticket
    ) {
        // Your code here.
        return $post_title;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$post_title` The event title.
- *`object`* `$ticket` The ticket object.

## Returns

`string` 

## Files

- [src/mt-reports.php:635](https://github.com/joedolson/my-tickets/blob/master/src/mt-reports.php#L635)
```php
apply_filters( 'mt_the_title', $post->post_title, $post )
```

- [src/mt-cart.php:982](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L982)
```php
apply_filters( 'mt_the_title', $event_title, $event )
```

- [src/mt-templating.php:587](https://github.com/joedolson/my-tickets/blob/master/src/mt-templating.php#L587)
```php
apply_filters( 'mt_the_title', $ticket->post_title, $ticket )
```



[← All Hooks](Hooks)
