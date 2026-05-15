
Show custom fields/content in event creation inside My Calendar. Inserted at the end of the form.

## Auto-generated Example

```php
add_filter(
   'mt_custom_data_fields',
    function(
        {string} $form,
        {array} $registration,
        {object} $data
    ) {
        // Your code here.
        return $form;
    },
    10,
    3
);
```

## Parameters

- *`{string}`* `$form` HTML Output. Default empty.
- *`{array}`* `$registration` Saved event data.
- *`{object}`* `$data` Event data.

## Returns

`{string}` 

## Files

- [src/mt-processing.php:427](https://github.com/joedolson/my-tickets/blob/master/src/mt-processing.php#L427)
```php
apply_filters( 'mt_custom_data_fields', '', $registration, $data )
```



[← All Hooks](Hooks)
