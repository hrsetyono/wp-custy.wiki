```php
'rootTypography' => [
  'type' => 'ct-typography',
  'label' => __( 'Root Typography' ),
  'isDefault' => true,
  'value' => blocksy_typography_default_values([
    'family' => 'Default',
    'variation' => 'n400',   // n = normal, i = italic, 400 = font weight
    'size' => '16px',
    'line-height' => '1.65',
    'letter-spacing' => '0',
    'text-transform' => 'none',   // uppercase | capitalize
    'text-decoration' => 'none',  // underline | line-through
  ]),
  'setting' => [ 'transport' => 'postMessage' ],
],
```