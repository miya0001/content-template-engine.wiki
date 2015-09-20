## Custom filtes for WordPress

There are some custom filters from WordPress's validation functions.

* `esc_html`
* `esc_attr`
* `esc_textarea`
* `esc_url`
* `esc_js`

For example:

```
{{ post.post_title | esc_html }}
```

## Default filters

See [Twig documentation](http://twig.sensiolabs.org/documentation).