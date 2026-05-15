
Filter the available choices for how long general admissions tickets are valid.

## Auto-generated Example

```php
add_filter(
   'mt_validity_options',
    function( {array} $validity ) {
        // Your code here.
        return $validity;
    }
);
```

## Parameters

- *`{array}`* `$validity` Associative array of validity options.

## Returns

`{array}` 

## Files

- [src/mt-processing.php:74](https://github.com/joedolson/my-tickets/blob/master/src/mt-processing.php#L74)
```php
apply_filters( 'mt_validity_options', $validity )
```



[← All Hooks](Hooks)
