![](https://raw.github.com/hrsetyono/cdn/master/edje-blocksy/type-color.jpg)

```php
'fontColor' => [
  'label' => __( 'Font Color' ),
  'desc' => '__( 'Body text color' )',
  'type'  => 'ct-color-picker',
  'skipEditPalette' => true,
  'design' => 'inline',
  'setting' => [ 'transport' => 'postMessage' ], // prevent auto reload
  'value' => [
    'default' => [ 'color' => 'var(--c4)' ],  // palette no.4
    'hover' => [ 'color' => 'var(--c1)' ],    // palette no.1
  ],
  'pickers' => [
    [
      'title' => 'Initial',
      'id' => 'default',
    ],
    [
      'title' => 'Hover',
      'id' => 'hover',
    ],
  ],
],
```