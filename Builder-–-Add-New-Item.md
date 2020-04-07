## Add New Header Item

```php
add_filter( 'custy_header_items', function( $items ) {} );
```

**EXAMPLE**

Let's make a FREE TEXT item that contains... any text.

First, **append the item** and its options into the `$items` array:

```php
add_filter( 'custy_header_items', function( $items ) {

  $items['free-text'] = [
    'title' => __( 'Free Text' ),
    'css_selector' => '[data-header="free-text"]',
    'options' => [

      'content' => [
        'label' => __( 'Content' ),
        'type' => 'wp-editor',
        'disableRevertButton' => true,
        'tinymce' => [
          'toolbar1' => 'bold,italic,link,bullist,numlist',
          'toolbar2' => ''
        ],
      ],

      'textColor' => [
        'label' => __( 'Text Color' ),
        'type'  => 'ct-color-picker',
        'pickers' => [
          'default' => __( 'Default' ),
          'link' => __( 'Link' ),
        ],
        'css' => [
          '--textColor' => 'default',
          '--linkColor' => 'link'
        ]
      ],

    ]
  ];

  return $items;
} );
```

Then, define the **default values** of that new item:

```php
add_filter( 'custy_default_values', function( $defaults ) {

  $defaults['header']['free-text'] = [
    'content' => 'Sample Text',
    'textColor' => [
      'default' => [ 'color' => 'var(--text)' ],
      'link' => [ 'color' => 'var(--main)' ],
    ],
  ];

  return $defaults;
} );
```

Done! Now you have a new item in your Header Builder

![](https://raw.github.com/hrsetyono/cdn/master/blocksy/header-new-item.jpg)

## Add New Footer Item

Same process but with different filter:

```php
add_filter( 'custy_footer_items', function( $items ) {} );
```