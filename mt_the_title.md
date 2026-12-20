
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

- [src/mt-reports.php:668](https://github.com/joedolson/my-tickets/blob/master/src/mt-reports.php#L668)
```php
apply_filters( 'mt_the_title', $post->post_title, $post )
```

- [src/mt-templating.php:592](https://github.com/joedolson/my-tickets/blob/master/src/mt-templating.php#L592)
```php
apply_filters( 'mt_the_title', $ticket->post_title, $ticket )
```

- [src/mt-cart.php:1043](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L1043)
```php
apply_filters( 'mt_the_title', $event_title, $event )
```



[← All Hooks](Hooks)
