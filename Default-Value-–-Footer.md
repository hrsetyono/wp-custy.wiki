**NOTE:** Everything here are under the key `footer`.

So to override one of the items, you need to write it like this:

```php
add_filter( 'custy_default_values', function( $defaults ) {

  $defaults['footer']['top-row'] = wp_parse_args( [
    'items_per_row' => '2',
    '2_columns_layout' => [
      'desktop' => '2fr 1fr',
      'tablet' => 'stacked',
    ],
  ], $defaults['footer']['top-row'] );

  return $defaults;
});
```

**TABLE OF CONTENT**

- [Rows](#rows)
- [Menu](#menu)
- [Social Links](#social-links)
- [Copyright](#copyright)
- [Widgets](#widgets)

To modify the default placements, [read here](Default-Value#footer-placements).

## Rows

```php
'top-row' => [
  'items_per_row' => 1,
  '2_columns_layout' => [
    'desktop' => 'repeat(2, 1fr)',
    'tablet' => 'stacked',
  ],
  '3_columns_layout' => [
    'desktop' => 'repeat(3, 1fr)',
    'tablet' => 'stacked',
  ],
  '4_columns_layout' => [
    'desktop' => 'repeat(4, 1fr)',
    'tablet' => 'stacked',
  ],
  'row_visibility' => [
    'desktop' => true,
    'tablet' => true,
    'mobile' => true
  ],

  //
  'rowBackground' => blocksy_background_default_value([
    'background_type' => 'color',
    'backgroundColor' => [
      'default' => [ 'color' => 'var(--text)' ],
    ],
  ]),
  'rowTextColor' => [
    'default' => [ 'color' => 'var(--textInvert)' ],
    'hover' => [ 'color' => 'var(--mainLight)' ]
  ],
  'rowTextSize' => 'var(--fontSize)',
  'row_padding' => 'small', // none | small | medium | large
  'row_alignment' => 'center'
],

'middle-row' => wp_parse_args( [
  'items_per_row' => 2,
  '2_columns_layout' => [
    'desktop' => '1fr 2fr',
    'tablet' => 'stacked',
  ],
  'row_padding' => 'large',

], $defaults['footer']['top-row'] ),

'bottom-row' => wp_parse_args( [
  'items_per_row' => 1,
  'rowTextSize' => 'var(--smallFontSize)',
  'row_alignment' => 'center'

], $defaults['footer']['top-row'] ),
```

## Menu

```php
'menu' => [
  'menu' => blocksy_get_default_menu(),
  'menu_style' => 'only-parent', // only-parent | include-children
]
```

## Social Links

```php
'social' => [
  'social_links' => [
    [ 'id' => 'facebook', 'enabled' => true ],
    [ 'id' => 'twitter', 'enabled' => true ],
    [ 'id' => 'instagram', 'enabled' => true ],
  ],
  'icon_color' => 'official',
  'customColor' => [
    'icon' => [ 'color' => 'var(--textInvert)' ],
    'background' => [ 'color' => 'var(--main)' ]
  ],
  'icon_style' => 'circle',
  'has_label' => 'no',
  'label_visibility' => [
    'desktop' => true,
    'tablet' => false,
    'mobile' => false
  ],
],
```

## Copyright

```php
'copyright' => [
  'copyright_text' => __( 'Copyright &copy; [current-year] - [site-title]' ),
],
```

## Widgets

```php
'widget-area-1' => [
  'widget' => 'footer-widget-1',
],
'widget-area-2' => [
  'widget' => 'footer-widget-2',
],
'widget-area-3' => [
  'widget' => 'footer-widget-3',
],
'widget-area-4' => [
  'widget' => 'footer-widget-4',
],
```

You need to register those widgets first:

```php
register_sidebar( [
  'id' => 'footer-widget-1',
  'name' => 'Footer Widget 1',
] );

// ...
```