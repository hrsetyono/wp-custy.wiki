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
    'toolbar2' => '',
  ],
],
```

**AVAILABLE TOOLBAR**

- `formatselect` (The dropdown where you can choose Heading 1 - 6)
- `wp_adv` (Toggle the 2nd Toolbar - You must add this in 1st Toolbar if planning to use 2nd Toolbar)
- `bold`
- `italic`
- `link`
- `bullist` (Bullet List)
- `numlist` (Numbered List)
- `undo`
- `redo`
- `alignleft`
- `aligncenter`
- `alignright`
- `strikethrough`
- `hr`
- `forecolor` (Add text color - not recommended since the UI is poor)
- `pastetext` (Paste as Text - remove formatting when copying from Word)
- `removeformat`
- `charmap` (Show a popup to insert Symbol)

## Value Format

```php
'copyright_text' => __( 'Copyright &copy; [current-year] - [site-title]' )
```