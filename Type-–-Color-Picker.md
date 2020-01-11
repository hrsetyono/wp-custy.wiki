![](https://raw.github.com/hrsetyono/cdn/master/blocksy/type-color.jpg)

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

## Value Format

```php
'buttonTextColor' => [
  'default' => [ 'color' => 'var(--main)' ],
  'hover' => [ 'color' => 'var(--mainDark)' ],
],
```

The key "default" and "hover" must be the same as defined in `pickers`.

## Edit Color Palette

You can change the color selection at the top of popup by going to "Core Settings" section.

[Read More](Built-in-Settings)