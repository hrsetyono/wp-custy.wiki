You can define the default value with this filter during `after_setup_theme` action.

```php
add_filter( 'custy_default_values', function( $defaults ) {
  return wp_parse_args( [
  
    'option1' => 'value',
    'option2' => 'value',
    // ...
  
  ], $defaults );
});
```