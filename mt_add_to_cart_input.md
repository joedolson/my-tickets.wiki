
Filter the add to cart input field.

## Auto-generated Example

```php
add_filter(
   'mt_add_to_cart_input',
    function(
        {string} $input,
        {string} $input_type,
        {string} $type,
        {int} $value,
        {string} $attributes,
        {string} $disable,
        {int} $max,
        {int} $available,
        {int} $event_id
    ) {
        // Your code here.
        return $input;
    },
    10,
    9
);
```

## Parameters

- *`{string}`* `$input` Default input form field.
- *`{string}`* `$input_type` Type of input requested.
- *`{string}`* `$type` Event ticket type.
- *`{int}`* `$value` Default value set.
- *`{string}`* `$attributes` String of field attributes provided for input.
- *`{string}`* `$disable` Attribute to set field as disabled.
- *`{int}`* `$max` Max value allowed.
- *`{int}`* `$available` Number of tickets available.
- *`{int}`* `$event_id` Event ID.

## Returns

`{string}` 

## Files

- [src/mt-add-to-cart.php:696](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L696)
```php
apply_filters(
				'mt_add_to_cart_input',
				"<input type='$input_type' name='mt_tickets[$type]' id='mt_tickets_$type" . '_' . "$event_id' class='tickets_field' value='$value' $attributes aria-labelledby='mt_tickets_label_$type" . '_' . $event_id . " mt_tickets_data_$type'$disable />$button_up$button_down",
				$input_type,
				$type,
				$value,
				$attributes,
				$disable,
				$max,
				$available,
				$event_id
			)
```

- [src/mt-add-to-cart.php:801](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L801)
```php
apply_filters(
				'mt_add_to_cart_input',
				"<input type='$input_type' name='mt_tickets[$type]' $attributes id='mt_tickets_$type" . '_' . "$event_id' class='tickets_field' value='$value' aria-labelledby='mt_tickets_label_$type" . '_' . $event_id . " mt_tickets_data_$type' />$button_up$button_down",
				$input_type,
				$type,
				$value,
				$attributes,
				'',
				$remaining,
				$available,
				$event_id
			)
```



[← All Hooks](Hooks)
