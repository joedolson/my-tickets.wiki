
## EDD_SL_Plugin_Updater.php

- [`edd_sl_api_request_verify_ssl`](edd_sl_api_request_verify_ssl)
- [`edd_sl_plugin_updater_api_params`](edd_sl_plugin_updater_api_params) Filters the parameters sent in the API request.
- [`post_edd_sl_plugin_updater_setup`](post_edd_sl_plugin_updater_setup) Fires after the $edd_plugin_data is setup.

## class-mt-short-cart-widget.php

- [`widget_title`](widget_title)

## data-utilities.php

- [`mt_expiration_window`](mt_expiration_window) Filter the length of time data is stored. (Shopping carts, unique IDs).

## mt-add-to-cart.php

- [`mt_add_to_cart_fields`](mt_add_to_cart_fields) Filter visible fields added to My Tickets add to cart form. Inserted between standard fields and submit button.
- [`mt_add_to_cart_hidden_fields`](mt_add_to_cart_hidden_fields) Filter hidden fields added to My Tickets add to cart form.
- [`mt_add_to_cart_input`](mt_add_to_cart_input) Filter the add to cart input field.
- [`mt_add_to_cart_text`](mt_add_to_cart_text)
- [`mt_admin_only_ticket`](mt_admin_only_ticket) Set a ticket type as only available to administrators. Return true to hide ticket types from the public.
- [`mt_after_remaining_text`](mt_after_remaining_text) Append text after the 'remaining tickets' text in the cart form.
- [`mt_button_legend_text`](mt_button_legend_text)
- [`mt_cannot_send_by_email_text`](mt_cannot_send_by_email_text)
- [`mt_cart_date_format`](mt_cart_date_format) Filter the date format used in add to cart and cart.
- [`mt_cart_default_value`](mt_cart_default_value) Filter the default ticket input value. Sets the default number of tickets to order.
- [`mt_cart_time_format`](mt_cart_time_format) Filter the time format used in add to cart and cart.
- [`mt_custom_event_limit`](mt_custom_event_limit) Filter the number of remaining tickets that trigger automatic closing of online ticket sales.
- [`mt_default_available`](mt_default_available) Filter default number of tickets considered available under General Admission. General Admission uses a floating value of available tickets, so there's no real limit; this value does limit the number of tickets that can be purchased at once, however.
- [`mt_event_sold_out`](mt_event_sold_out)
- [`mt_extra_label`](mt_extra_label) Add additional labeling appended to ticket type information.
- [`mt_get_message_text`](mt_get_message_text)
- [`mt_handling_total`](mt_handling_total) Filter the handling ticket based on gateway selected.
- [`mt_max_sale_per_event`](mt_max_sale_per_event) Filter maximum sale per event. Limits number of tickets that can be purchased at a time.
- [`mt_price_in_label`](mt_price_in_label) Filter whether the price should be shown in the label or as an aria-described field after the input.
- [`mt_sales_closed`](mt_sales_closed)
- [`mt_show_form_when_soldout`](mt_show_form_when_soldout) Filter to set whether the 'add to cart' form should be visible when the engagement is sold out.
- [`mt_ticket_handling_notice`](mt_ticket_handling_notice) Filter the string used to notify users about per-ticket handling charges.
- [`mt_ticket_handling_price`](mt_ticket_handling_price) Filter the amount charged for ticket handling on a particular event.
- [`mt_ticket_price_label`](mt_ticket_price_label) Filter the displayed ticket price.
- [`mt_ticket_sales_close_text`](mt_ticket_sales_close_text) Filter the notification for when ticket sales will close.
- [`mt_ticket_sales_closed_content`](mt_ticket_sales_closed_content) Append additional content to the ticket sales closed notification.
- [`mt_ticket_settings`](mt_ticket_settings) Filter value data about a specific type of ticket.
- [`mt_ticket_type_sales_closed`](mt_ticket_type_sales_closed) Filter whether a ticket type that has closed will be shown for an event.
- [`mt_tickets_at_boxoffice_content`](mt_tickets_at_boxoffice_content) Append additional content to the tickets only available at the box office notification.
- [`mt_tickets_available_discrete_text`](mt_tickets_available_discrete_text) Filter the string describing the number of tickets available as a number.
- [`mt_tickets_close_value`](mt_tickets_close_value) Filter when online ticket sales should close based on availability. Default 0; sales close when sold out.
- [`mt_tickets_remaining_continuous_text`](mt_tickets_remaining_continuous_text) Filter tickets remaining text for continuously sold events.
- [`mt_tickets_remaining_discrete_text`](mt_tickets_remaining_discrete_text) Filter the string describing the number of tickets remaining as a fraction.
- [`mt_tickets_soldout`](mt_tickets_soldout)
- [`mt_tickets_soldout_content`](mt_tickets_soldout_content) Append additional content to the tickets sold out notification.
- [`mt_tickets_still_remaining_text`](mt_tickets_still_remaining_text) Filter the text used to indicate that tickets are remaining after sales have closed.

## mt-ajax.php

- [`mt_add_to_cart_ajax_field_handler`](mt_add_to_cart_ajax_field_handler) Filter submitted data after cart update.
- [`mt_ajax_updated_success`](mt_ajax_updated_success)
- [`mt_ajax_updated_unchanged`](mt_ajax_updated_unchanged)
- [`mt_save_address_failure`](mt_save_address_failure)
- [`mt_save_address_success`](mt_save_address_success)
- [`mt_update_cart_field_handler`](mt_update_cart_field_handler)

## mt-cart-handler.php

- [`mt_acquire_db_lock`](mt_acquire_db_lock) Filter the result of a database advisory lock acquisition.
- [`mt_after_insert_payment`](mt_after_insert_payment) Action immediately after new payment post is created.
- [`mt_apply_discounts`](mt_apply_discounts)
- [`mt_cached_pages_to_refresh`](mt_cached_pages_to_refresh)
- [`mt_generate_ticket_id`](mt_generate_ticket_id)
- [`mt_handle_custom_cart_data`](mt_handle_custom_cart_data) Handle custom cart data.
- [`mt_is_virtual_inventory`](mt_is_virtual_inventory) Filter whether a particular event uses virtual inventory. Return 'virtual' to use the virtual inventory, 'actual' to use completed purchases only.
- [`mt_release_db_lock`](mt_release_db_lock) Filter the result of a database advisory lock release.
- [`mt_virtual_inventory`](mt_virtual_inventory) Filter the virtual inventory array.

## mt-cart.php

- [`mt_address_legend`](mt_address_legend) Filter the legend text for the shipping address fieldset.
- [`mt_cart_custom_confirmations`](mt_cart_custom_confirmations) Filter cart custom field confirmations when generating the payment confirmation screen.
- [`mt_cart_datetime`](mt_cart_datetime)
- [`mt_cart_handling_text`](mt_cart_handling_text)
- [`mt_cart_hidden_fields`](mt_cart_hidden_fields)
- [`mt_cart_is_empty`](mt_cart_is_empty)
- [`mt_cart_is_empty_text`](mt_cart_is_empty_text) Cart is empty text.
- [`mt_cart_ticket_total_text`](mt_cart_ticket_total_text) Filter the ticket total text.
- [`mt_cart_total_content`](mt_cart_total_content) Filter additional content inside the mt_cart_total container..
- [`mt_cart_total_text`](mt_cart_total_text)
- [`mt_confirmed_transaction`](mt_confirmed_transaction) Filter messages shown below a transaction that has been confirmed.
- [`mt_confirmed_transaction_before`](mt_confirmed_transaction_before) Filter messages shown above a transaction that has been confirmed.
- [`mt_content_after_cart`](mt_content_after_cart)
- [`mt_content_before_cart`](mt_content_before_cart)
- [`mt_custom_notices`](mt_custom_notices)
- [`mt_filter_custom_field_output`](mt_filter_custom_field_output)
- [`mt_form_wrapper`](mt_form_wrapper)
- [`mt_gateway`](mt_gateway)
- [`mt_generate_cart_total`](mt_generate_cart_total)
- [`mt_home_breadcrumb_url`](mt_home_breadcrumb_url)
- [`mt_include_update_column`](mt_include_update_column)
- [`mt_invite_login_or_register`](mt_invite_login_or_register)
- [`mt_link_title`](mt_link_title) Filter the title used in the My Tickets shopping cart for an event.
- [`mt_login_html`](mt_login_html)
- [`mt_no_multiple_registration`](mt_no_multiple_registration)
- [`mt_payment_form_args`](mt_payment_form_args)
- [`mt_purchase_completed`](mt_purchase_completed) Purchase is now completed.
- [`mt_register_html`](mt_register_html)
- [`mt_render_confirm`](mt_render_confirm)
- [`mt_render_field`](mt_render_field)
- [`mt_render_ticket_type_message`](mt_render_ticket_type_message)
- [`mt_response_messages`](mt_response_messages) Filter the message displayed to customers after handling a purchase. Output should be text only.
- [`mt_return_link`](mt_return_link)
- [`mt_shipping_countries`](mt_shipping_countries) Filter the available array of countries for shipping addresses.
- [`mt_shipping_fields`](mt_shipping_fields)
- [`mt_shipping_note`](mt_shipping_note) Filter the shipping note text.
- [`mt_show_in_cart_fields`](mt_show_in_cart_fields) Show custom fields associated with individual cart items.
- [`mt_show_shipping_address`](mt_show_shipping_address) Filter whether to show the shipping address fields, ignoring other settings.
- [`mt_submit_button_text`](mt_submit_button_text) Filter the submit button text.
- [`mt_ticket_sales_closed`](mt_ticket_sales_closed) Executed an action when ticket sales are transitioned from open to closed.
- [`mt_ticket_type_close_sales`](mt_ticket_type_close_sales) Executed an action when ticket sales are transitioned from open to closed for a specific ticket type.
- [`mt_ticketing_availability`](mt_ticketing_availability)

## mt-cpt.php

- [`mt_add_custom_fields`](mt_add_custom_fields)
- [`mt_format_transaction`](mt_format_transaction)
- [`mt_modify_email_body`](mt_modify_email_body) Filter the recipient of admin closure and sold out email notifications.
- [`mt_opt_out_text`](mt_opt_out_text)
- [`mt_payment_purchase_information_bottom`](mt_payment_purchase_information_bottom) Append data at the bottom of the payment information sidebar.
- [`mt_payment_purchase_information_top`](mt_payment_purchase_information_top) Append data at the top of the payment information sidebar.
- [`mt_registration_tickets_options`](mt_registration_tickets_options) Filter ticketing options available.
- [`mt_save_payment_fields`](mt_save_payment_fields) Action run when payment is saved.
- [`mt_show_in_payment_fields`](mt_show_in_payment_fields) Append custom field data at end of the payment information sidebar, inside the 'Custom Field Data' section.

## mt-fields-api.php

- [`mt_apply_custom_field_rules`](mt_apply_custom_field_rules) Filter the boolean value that indicates whether a custom field should be shown on an event.
- [`mt_custom_data_format_output`](mt_custom_data_format_output)
- [`mt_custom_display_field`](mt_custom_display_field) Customize the display of a custom field.
- [`mt_custom_field_saved`](mt_custom_field_saved) Execute a custom action when saving custom field data.
- [`mt_custom_fields`](mt_custom_fields) Hook to add custom fields.
- [`mt_custom_ticket_display_field`](mt_custom_ticket_display_field)
- [`mt_custom_ticket_format_output`](mt_custom_ticket_format_output) Filter the formatted output for a custom ticket field.
- [`mt_field_parameters`](mt_field_parameters) Modify a custom field's characteristics prior to rendering.

## mt-gateway-settings.php

- [`mt_gateway_settings`](mt_gateway_settings) Filter My Tickets gateway settings before saving.
- [`mt_gateway_update_settings`](mt_gateway_update_settings) Filter message appended to gateway settings updated notification.

## mt-notifications.php

- [`mt_admin_email_sent`](mt_admin_email_sent) Action triggered after admin email is sent.
- [`mt_apply_total_discount`](mt_apply_total_discount)
- [`mt_closure_body`](mt_closure_body) Filter the "ticket sales closed" email body sent to administrators.
- [`mt_closure_recipient`](mt_closure_recipient) Filter the recipient of admin closure and sold out email notifications.
- [`mt_closure_subject`](mt_closure_subject) Filter the "ticket sales closed" email subject sent to administrators.
- [`mt_custom_ticket_output`](mt_custom_ticket_output)
- [`mt_custom_tickets_fields`](mt_custom_tickets_fields)
- [`mt_event_notes`](mt_event_notes)
- [`mt_filter_email_headers`](mt_filter_email_headers)
- [`mt_format_array`](mt_format_array)
- [`mt_format_notes`](mt_format_notes)
- [`mt_format_receipt`](mt_format_receipt)
- [`mt_get_event_link`](mt_get_event_link) Filter the link to a ticketed event.
- [`mt_handling_charge_of`](mt_handling_charge_of)
- [`mt_html_email_body_styles`](mt_html_email_body_styles) Filter the wrapper styles used for HTML email messages.
- [`mt_html_email_footer`](mt_html_email_footer) Filter the footer used for HTML email messages.
- [`mt_html_email_h1_styles`](mt_html_email_h1_styles) Filter the wrapper styles used for HTML email messages.
- [`mt_html_email_header`](mt_html_email_header) Filter the header used for HTML email messages.
- [`mt_html_email_wrapper_styles`](mt_html_email_wrapper_styles) Filter the wrapper styles used for HTML email messages.
- [`mt_notifications_data`](mt_notifications_data)
- [`mt_purchased_ga_tickets_format`](mt_purchased_ga_tickets_format)
- [`mt_purchased_tickets_format`](mt_purchased_tickets_format)
- [`mt_purchaser_email_sent`](mt_purchaser_email_sent) Action triggered after purchaser email is sent.
- [`mt_soldout_body`](mt_soldout_body) Filter the "ticket sales sold out" email body sent to administrators.
- [`mt_soldout_subject`](mt_soldout_subject) Filter the "ticket sales sold out" email subject sent to administrators.
- [`mt_ticket_type_label`](mt_ticket_type_label)

## mt-payment-settings.php

- [`mt_currencies`](mt_currencies) Filter array of available currencies. Currencies available vary depending on payment gateway used.
- [`mt_payment_settings`](mt_payment_settings) Filter My Tickets payment settings before saving.
- [`mt_payment_settings_fields`](mt_payment_settings_fields) Add payment settings fields.
- [`mt_payment_update_settings`](mt_payment_update_settings) Filter message appended to settings updated notification.

## mt-payment.php

- [`mt_filter_payment_data`](mt_filter_payment_data) Filter payment data before saving results into database and sending notifications.
- [`mt_successful_payment`](mt_successful_payment) Take action when a payment is completed successfully.

## mt-processing.php

- [`mc_event_registration`](mc_event_registration)
- [`mc_event_registration_form`](mc_event_registration_form) Filter generated form for event creation inside My Calendar.
- [`mt_apply_event_discounts`](mt_apply_event_discounts)
- [`mt_custom_data_fields`](mt_custom_data_fields) Show custom fields/content in event creation inside My Calendar. Inserted at the end of the form.
- [`mt_members_discount`](mt_members_discount)
- [`mt_registration_options`](mt_registration_options) Filter event registration options for an event before saving.
- [`mt_validity_options`](mt_validity_options) Filter the available choices for how long general admissions tickets are valid.

## mt-reports.php

- [`mt_custom_total_line_event`](mt_custom_total_line_event)
- [`mt_custom_total_line_time`](mt_custom_total_line_time)
- [`mt_default_report_start_date`](mt_default_report_start_date) Set default report start date for initial view on reports by time.
- [`mt_format_report_field`](mt_format_report_field) Apply custom formatting on a custom field value in reports.
- [`mt_header_columns`](mt_header_columns) Filter the column headers.
- [`mt_printable_report_back`](mt_printable_report_back)
- [`mt_reports_age_limit`](mt_reports_age_limit) Filter the event age limit applied for showing events in the reports dropdown.
- [`mt_select_events_args`](mt_select_events_args) Filter the arguments used to select events shown in the reports dropdown.
- [`mt_select_events_count`](mt_select_events_count)
- [`mt_the_title`](mt_the_title) Filter the event title as shown on tickets.

## mt-schema.php

- [`mt_offers_schema`](mt_offers_schema) Filter the Schema.org Offer data for a ticketed post.
- [`mt_post_event_schema`](mt_post_event_schema) Filter Schema.org Event data for a ticketed post that is not a My Calendar event.

## mt-settings.php

- [`mt_cart_custom_fields`](mt_cart_custom_fields) Filter cart custom fields when generating the shopping cart.
- [`mt_datepicker_html`](mt_datepicker_html) Filter the My Tickets datepicker output.
- [`mt_display_tags`](mt_display_tags)
- [`mt_license_fields`](mt_license_fields)
- [`mt_save_license`](mt_save_license) Return messages when saving licenses for premium add-ons.
- [`mt_settings_fields`](mt_settings_fields) Filter the ticket purchase message settings fields.
- [`mt_status_types`](mt_status_types) Filter the status types for ticket notifications.
- [`mt_update_settings`](mt_update_settings)

## mt-shortcodes.php

- [`mt_default_ticketed_events`](mt_default_ticketed_events) Set an array of default event IDs to show in the [tickets] shortcode. Only runs if the 'events' shortcode attribute is false.
- [`mt_quick_cart_checkout`](mt_quick_cart_checkout)
- [`mt_quick_cart_ticket_text`](mt_quick_cart_ticket_text)
- [`mt_ticket_template_array`](mt_ticket_template_array) Filter the data used to draw event templates in the [tickets] shortcode.

## mt-templating.php

- [`mt_cart_purchase_date`](mt_cart_purchase_date) HTML formatting of purchase date on receipts.
- [`mt_create_location_object`](mt_create_location_object) Filter location objects saved with events. Expects a My Calendar structured location object.
- [`mt_hcard`](mt_hcard) Filter the hcard output in My Tickets.
- [`mt_qrcode_options`](mt_qrcode_options) Filter QRCode configuration options passed to QROptions. See https://github.com/chillerlan/php-qrcode/wiki/Advanced-usage.
- [`mt_show_total`](mt_show_total) Update total paid shown on receipt.
- [`mt_ticket_type`](mt_ticket_type) Filter the ticket type label shown on tickets.
- [`mt_ticket_validity_expiration_date`](mt_ticket_validity_expiration_date)
- [`mt_ticket_validity_sale_date`](mt_ticket_validity_sale_date)
- [`mt_ticket_verified`](mt_ticket_verified)
- [`mt_validity_date_format`](mt_validity_date_format) PHP Date format string used for the date general admission tickets are valid until.
- [`the_title`](the_title) Filter the event title as shown on tickets.

## mt-ticketing-settings.php

- [`mt_custom_ticket_image_option`](mt_custom_ticket_image_option)
- [`mt_ticketing_settings`](mt_ticketing_settings) Filter settings array before saving option.
- [`mt_ticketing_settings_fields`](mt_ticketing_settings_fields) Insert additional settings fields at top of global ticketing options.
- [`mt_ticketing_update_settings`](mt_ticketing_update_settings) Filter updated settings messages appended to the 'My Tickets: Ticketing Defaults saved' message.

## mt-tickets.php

- [`mt_get_events_count`](mt_get_events_count) Filter number of events to show by default in the list of current events.
- [`mt_get_ticket_ids_query`](mt_get_ticket_ids_query) Customize arguments for events to show with the [tickets] shortcode.

## my-tickets.php

- [`mt_import_gateways`](mt_import_gateways) Internal use only: register an additional payment gateway for My Tickets.
- [`mt_money_format`](mt_money_format) Filter money formatting.
- [`mt_money_format_spacer`](mt_money_format_spacer) Filter the character used to separate the currency symbol from the value.
- [`mt_receive_ipn`](mt_receive_ipn)
- [`mt_redirect`](mt_redirect) Force add to cart redirect. Return 1 to override plugin settings and redirect to the shopping cart after tickets are added to the cart.
- [`mt_registration_permissions`](mt_registration_permissions) Set capability required to manage My Tickets settings. Default `manage_options`.
- [`mt_setup_gateways`](mt_setup_gateways) Filter gateway settings fields.

## offline.php

- [`mt_custom_charges`](mt_custom_charges)
- [`mt_gateway_button_text`](mt_gateway_button_text)
- [`mt_offline_form`](mt_offline_form)

## paypal.php

- [`mt_paypal_form`](mt_paypal_form)
- [`mt_paypal_item_name`](mt_paypal_item_name)

## receipt.php

- [`mt_custom_receipt`](mt_custom_receipt) Filter for adding custom content to the receipt.

## tickets.php

- [`mt_custom_ticket`](mt_custom_ticket) Filter for adding custom content to the ticket.
