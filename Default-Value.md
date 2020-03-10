## Override Default Values

The code below has to be executed during `after_theme_setup` action.

```php
add_filter( 'custy_default_values', function( $defaults ) {

  $defaults['colorPalette'] = [
    'color1' => [ 'color' => '#1976d2' ],
    'color2' => [ 'color' => '#0d47a1' ],
    'color3' => [ 'color' => '#bbdefb' ],
    'color4' => [ 'color' => '#4caf50' ],
    'color5' => [ 'color' => '#c8e6c9' ],
  ];

  return $defaults;
});
```

Below are the list of default values for built-in options:

- [Core Sections](Default-Value-–-Core)
- [Header](Default-Value-–-Header)
- [Footer](Default-Value-–-Footer)