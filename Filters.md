## Custom filtes for WordPress

There are some custom filters from WordPress's validation functions.

### Post filters

* `the_content` - `{{ post | post_content }}` or `{{ post.ID | post_content }}`
* `the_excerpt` - `{{ post | the_excerpt }}` or `{{ post.ID | the_excerpt }}`
* `the_permalink` -`{{ post | the_permalink }}` or `{{ post.ID | the_permalink }}`
* `the_postthumbnail` - `{{ post | the_postthumbnail }}` or `{{ post.ID | the_postthumbnail }}`
* `the_author` - `{{ post | the_author }}` or `{{ post.ID | the_author }}`
* `the_date` - `{{ post | the_date }}` or `{{ post.ID | the_date }}`

### Validation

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