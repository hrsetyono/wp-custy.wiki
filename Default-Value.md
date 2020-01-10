You can define the default value with this filter during `after_setup_theme` action.

```php
add_filter( 'h_customizer_defaults', function( $defaults ) {
  return wp_parse_args( [
  
    'option1' => 'value',
    'option2' => 'value',
    // ...
  
  ], $defaults );
});
```