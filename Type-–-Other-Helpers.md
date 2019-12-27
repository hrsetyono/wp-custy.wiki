## 1. Divider

```php
blocksy_rand_md5() => [
  'type' => 'ct-divider',
],
```

## 2. Title

```php
blocksy_rand_md5() => [
  'type' => 'ct-title',
  'label' => __( 'Global Colors' ),
],
```

## 3. Condition

The `options` will only appear if the `condition` is fulfilled.

```php
blocksy_rand_md5() => [
  'type' => 'ct-condition',
  'condition' => [ 'sidebar_type' => 'type-2 | type-4' ],
  'options' => [
    'option1' => [],
    'option2' => [],
  ],
],
```