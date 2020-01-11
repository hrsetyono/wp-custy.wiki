Automatically output the setting as CSS by adding `css` argument like shown below:

```php
'formFontSize' => [
  'label' => __( 'Input Font Size' ),
  'type' => 'ct-slider',
  'units' => [
    'px' => [ 'min' => 14, 'max' => 24 ],
  ],
  'css' => '--formFontSize'
]
```

By default, it will be applied to `:root` selector

```css
:root {
  --formFontSize: 18px;
}
```

It will also add a toggle below the setting that reveals the CSS var name:

![](https://raw.github.com/hrsetyono/cdn/master/blocksy/css-description.jpg)

## Change CSS Selector

Add `css_selector` argument to **parent section**:

```php
add_filter( 'h_customizer_options', function( $sections ) {
return wp_parse_args( [ 'form' => [

  'title' => __( 'Form' ),
  'container' => [ 'priority' => 10 ],
  'css_selector' => 'form',

  'options' => [
    'formFontColor' => [ ... ],
    'formFontSize' => [ ... ],
  ]

] ], $sections );
} );
```

Now all the options under that section will be applied to `form` selector.

```css
form {
  --formFontColor: var(--text);
  --formFontSize: 18px;
}
```

It will also add a description below the Section's title showing what the selector is:

![](https://raw.github.com/hrsetyono/cdn/master/blocksy/css-selector-notice.jpg)

## Override Selector Individually

The `css_selector` argument can also be applied to any option to override the one from parent section:

```php
'formFontSize' => [
  'label' => __( 'Input Font Size' ),
  'type' => 'ct-slider',
  'units' => [
    'px' => [ 'min' => 14, 'max' => 24 ],
  ],
  'css_selector' => 'input',
  'css' => '--formFontSize'
]
```

Now the selector for `--formFontSize` is at `input`. But the other options still stay at `form`.

**TIP**: If you add `css_selector` to Tab or Panel, all the child options will be applied to that selector.

## Multiple CSS Values

Options like Color Picker can have multiple values in one setting. In that case, the `css` argument has to be multiple too:

```php
'formFontColor' => [
  'label' => __( 'Input Font Color' ),
  'type'  => 'ct-color-picker',
  'pickers' => [
    'default' => __( 'Initial' ),
    'focus' => __( 'Focus' ),
  ],
  'css' => [
    '--formFontColor': 'default.color',
    '--formFontColorFocus': 'focus.color'
  ]
],
```

The value `default.color` is array notation to get the value.