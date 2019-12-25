![](https://raw.github.com/hrsetyono/cdn/master/edje-blocksy/type-typography.jpg)

```php
'rootTypography' => [
  'type' => 'ct-typography',
  'label' => __( 'Root Typography' ),
  'isDefault' => true,
  'value' => blocksy_typography_default_values([
    'family' => 'Default',
    'variation' => 'n4',
    'size' => '16px',
    'line-height' => '1.65',
    'letter-spacing' => '0',
    'text-transform' => 'none',
    'text-decoration' => 'none',
  ]),
  'setting' => [ 'transport' => 'postMessage' ],
],
```

### `blocksy_typography_default_values( $values )`

- It completes any missing default values so the code doesn't crash.

### Variation

- `n` = normal
- `i` = italic
- The number is font-weight (`4` = 400 normal, `7` = 700 bold)

### Text Transform

- `uppercase`
- `capitalize`

### Text Decoration

- `underline`
- `line-through`