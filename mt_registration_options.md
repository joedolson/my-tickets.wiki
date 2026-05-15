
Filter event registration options for an event before saving.

## Auto-generated Example

```php
add_filter(
   'mt_registration_options',
    function(
        {array} $registration_options,
        {array} $post,
        {object} $data
    ) {
        // Your code here.
        return $registration_options;
    },
    10,
    3
);
```

## Parameters

- *`{array}`* `$registration_options` Saved options for this event.
- *`{array}`* `$post` POST data passed to function.
- *`{object}`* `$data` Event object.

## Returns

`{array}` 

## Files

- [src/mt-processing.php:729](https://github.com/joedolson/my-tickets/blob/master/src/mt-processing.php#L729)
```php
apply_filters( 'mt_registration_options', $registration_options, $post, $data )
```



[← All Hooks](Hooks)
