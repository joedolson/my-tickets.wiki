
Filter to set whether the 'add to cart' form should be visible when the engagement is sold out.

## Auto-generated Example

```php
add_filter(
   'mt_show_form_when_soldout',
    function(
        {bool} $show,
        {int} $event_id
    ) {
        // Your code here.
        return $show;
    },
    10,
    2
);
```

## Parameters

- *`{bool}`* `$show` Whether to show the form. Default false.
- *`{int}`* `$event_id` Event ID for event displayed.

## Returns

`{bool}` 

## Files

- [src/mt-add-to-cart.php:233](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L233)
```php
apply_filters( 'mt_show_form_when_soldout', true, $event_id )
```



[← All Hooks](Hooks)
