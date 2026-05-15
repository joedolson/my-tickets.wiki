
Set an array of default event IDs to show in the [tickets] shortcode. Only runs if the 'events' shortcode attribute is false.

## Auto-generated Example

```php
add_filter(
   'mt_default_ticketed_events',
    function(
        {array} $events,
        {array} $atts,
        {string} $content
    ) {
        // Your code here.
        return $events;
    },
    10,
    3
);
```

## Parameters

- *`{array}`* `$events` Array of event IDs.
- *`{array}`* `$atts` Shortcode attributes.
- *`{string}`* `$content` Shortcode contents.

## Returns

`{array}` 

## Files

- [src/mt-shortcodes.php:169](https://github.com/joedolson/my-tickets/blob/master/src/mt-shortcodes.php#L169)
```php
apply_filters( 'mt_default_ticketed_events', array(), $atts, $content )
```



[← All Hooks](Hooks)
