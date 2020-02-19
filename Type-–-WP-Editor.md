![](https://raw.github.com/hrsetyono/cdn/master/blocksy/type-wp-editor.jpg)

```php
'copyright_text' => [
  'label' => __( 'Copyright text' ),
  'type' => 'wp-editor',
  'disableRevertButton' => true,
  
  'quicktags' => false,
  'mediaButtons' => false,
  'tinymce' => [
    'toolbar1' => 'bold,italic,link,undo,redo',
  ],
],
```

## Value Format

```php
'copyright_text' => __( 'Copyright &copy; [current-year] - [site-title]' )
```