This plugin only gives you the Header / Footer data. You need to implement the rendering yourself.

```
CustyBuilder::get_header( $header_id );
CustyBuilder::get_footer( $footer_id );
```

Each of these functions can only be run ONCE per page to avoid clashing CSS.

**PARAMS**

- `$header_id` / `$footer_id` (string)  

    By default there is only 1 Header / Footer with the ID of `main`. You can add more by following [this guide](Builder-–-Add-New-Type).

## Rendering with Timber

Check out [Edje Theme](https://github.com/hrsetyono/edje-wp-theme) for an example of how to render the Header & Footer