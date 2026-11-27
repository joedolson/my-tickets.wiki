
Filter number of events to show by default in the list of current events.

## Auto-generated Example

```php
add_filter(
   'mt_get_events_count',
    function(
        int $count,
        array $atts,
        string $content
    ) {
        // Your code here.
        return $count;
    },
    10,
    3
);
```

## Parameters

- *`int`* `$count` Number of events to show.
- *`array`* `$atts` Array of attributes passed to [tickets] shortcode.
- *`string`* `$content` Contained content wrapped in [tickets] shortcode.

## Returns

`int` 

## Files

- [src/mt-tickets.php:132](https://github.com/joedolson/my-tickets/blob/master/src/mt-tickets.php#L132)
```php
apply_filters( 'mt_get_events_count', 20, $atts, $content )
```



[← All Hooks](Hooks)
