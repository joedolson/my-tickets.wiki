
Filter the wrapper styles used for HTML email messages.

## Auto-generated Example

```php
add_filter(
   'mt_html_email_h1_styles',
    function( {string} $styles ) {
        // Your code here.
        return $styles;
    }
);
```

## Parameters

- *`{string}`* `$styles` HTML styles.

## Returns

`{string}` 

## Files

- [src/mt-notifications.php:713](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L713)
```php
apply_filters( 'mt_html_email_h1_styles', $styles )
```



[← All Hooks](Hooks)
