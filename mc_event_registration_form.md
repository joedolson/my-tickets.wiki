
Filter generated form for event creation inside My Calendar.

## Auto-generated Example

```php
add_filter(
   'mc_event_registration_form',
    function(
        {string} $form,
        {bool} $has_data,
        {object} $data,
        {string} $context,
        {string} $original_form
    ) {
        // Your code here.
        return $form;
    },
    10,
    5
);
```

## Parameters

- *`{string}`* `$form` Form HTML.
- *`{bool}`* `$has_data` Whether this form has data.
- *`{object}`* `$data` Event object.
- *`{string}`* `$context` Public or admin view.
- *`{string}`* `$original_form` Form output before filter modifications.

## Returns

`{string}` 

## Files

- [src/mt-processing.php:442](https://github.com/joedolson/my-tickets/blob/master/src/mt-processing.php#L442)
```php
apply_filters( 'mc_event_registration_form', $form, $has_data, $data, $context, $original_form )
```



[← All Hooks](Hooks)
