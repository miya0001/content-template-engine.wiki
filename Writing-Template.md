## Variables

### Variables from $post object

$post is assigned by default to the template.

You can use `post` as `$post` in your template.

```
<p>{{ post.post_title }}</p>
```

Then:

```
<p>Hello World!</p>
```

### Variables from custom field

Variables from custom field is assigned too.

```
<p>{{ post.my_custom_field }}</p>
```

### Variables from Advanced Custom Field

```
<p>{{ acf.my_field }}</p>>
```