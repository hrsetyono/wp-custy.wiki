![](https://raw.github.com/hrsetyono/cdn/master/blocksy/type-image-uploader.jpg)

```php
'custom_logo' => [
  'label' => false,
  'type' => 'ct-image-uploader',
  'inline_value' => false,
  'attr' => [ 'data-height' => 'small' ],
],
```

## Value Format

If `inline_value` is true, it returns only Image ID:

```php
'custom_logo' => 530
```

If `inline_value` isn't set or false, it returns an array:

```php
'custom_logo' => [
  'attachment_id' => 530
  'url' => 'https://my-site.com/wp-content/uploads/2020/01/my-logo.jpg'
]
```