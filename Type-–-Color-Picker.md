![](https://raw.github.com/hrsetyono/cdn/master/blocksy/type-color-picker.jpg)

```php
'buttonTextColor' => [
  'label' => __( 'Button Text Color' ),
  'type'  => 'ct-color-picker',
  'pickers' => [
    'default' => __( 'Initial' ),
    'hover' => __( 'Hover' ),
  ],
],
```

- The color selection at the top of the popup is Color Palettes. They can be customized in [Core Settings](https://github.com/hrsetyono/edje-blocksy/wiki/Built-in-Settings#core-settings)

## Value Format

```php
'buttonTextColor' => [
  'default' => [ 'color' => 'var(--main)' ],
  'hover' => [ 'color' => 'var(--mainDark)' ],
],
```

- The key "default" and "hover" must be the same as defined in `pickers`.
- `var(--main)` is the value from color palette. From left-to-right in order are:
    - `var(--main)`
    - `var(--mainDark)`
    - `var(--mainLight)`
    - `var(--sub)`
    - `var(--subLight)`
    - `var(--text)`
    - `var(--textInvert)`
