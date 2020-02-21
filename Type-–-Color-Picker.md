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
- `var(--main)` is the value from color palette. See the image above, from left-to-right in order are:
    - `var(--main)`
    - `var(--mainDark)`
    - `var(--mainLight)`
    - `var(--sub)`
    - `var(--subLight)`
    - `var(--text)`
    - `var(--textInvert)`
- To change the color palette, go to General secion.

## Responsive

![](https://raw.github.com/hrsetyono/cdn/master/blocksy/type-color-picker-responsive.jpg)

```php
'buttonBackground' => [
  'label' => __( 'Background' ),
  'type'  => 'ct-color-picker',
  'pickers' => [
    'default' => __( 'Default' ),
    'hover' => __( 'Hover' ),
  ],
  
  'responsive' => [ 'desktop' => true, 'tablet' => false, 'mobile' => true ],
  'design' => 'block',
],
```

**NOTE**: If you want to enable all 3 sizes, simply say `responsive => true`

## Condition

You can set some of the colors to only appear on a certain conditions.

```php
'buttonBackground' => [
  'label' => __( 'Background' ),
  'type'  => 'ct-color-picker',
  'pickers' => [
    'default' => [
      'title' => __( 'Default' ),
      'condition' => [ 'button_style' => 'solid' ]
    ],
    'hover' => __( 'Hover' ),
  ],
],
```
