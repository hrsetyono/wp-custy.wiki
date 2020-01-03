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

## Conditional Color

You can set some of the colors to only appear during certain condition:

```php
'pickers' => [
  [
    'title' => __( 'Initial' ),
    'id' => 'default',
  ],
  [
    'title' => __( 'Hover' ),
    'id' => 'hover',
  ],
  [
    'title' => __( 'Text Alt' ),
    'id' => 'text',
    'condition' => [ 'content_link_type' => 'type-4|type-5' ]
  ],
],
```