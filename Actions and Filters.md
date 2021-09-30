This plugin includes the following action and filter hooks, which developers can utilize in a theme or other plugin to override specific markup or functionality.

Filters are the primary means of creating and editing layouts in this plugin.  For the full list of available layouts included in this plugin, as well as more information about this plugin's layout system, please see our [[Layouts docs|Layouts]].

## Navigation

### Layout hooks
- [`ucf_pegasus_list_display_default_before`](#ucf_pegasus_list_display_default_before)
- [`ucf_pegasus_list_display_default_content`](#ucf_pegasus_list_display_default_content)
- [`ucf_pegasus_list_display_default_after`](#ucf_pegasus_list_display_default_after)

### Other hooks
- [`ucf_pegasus_list_get_layouts`](#ucf_pegasus_list_get_layouts)

-----

## `ucf_pegasus_list_display_default_before`

Returns the "default" layout's opening markup for a Pegasus issue list.

### Parameters
- `$markup` _string_

    Existing HTML markup passed along by this filter hook

- `$items` _object|array_

    One or more feed items representing Pegasus issues

- `$args` _array_

    Arguments passed in to the `[ucf-pegasus-list]` shortcode

### Return

_string_: Opening HTML markup for the issue list

### Example usage

See [instructions on adding or editing existing layouts](./Layouts#adding-or-editing-an-existing-layout)


## `ucf_pegasus_list_display_default_content`

Returns the "default" layout's inner markup for a Pegasus issue list.

### Parameters
- `$markup` _string_

    Existing HTML markup passed along by this filter hook

- `$items` _object|array_

    One or more feed items representing Pegasus issues

- `$args` _array_

    Arguments passed in to the `[ucf-pegasus-list]` shortcode

- `$fallback_message` _string_

    A fallback message to display when `$items` is empty

### Return

_string_: Inner HTML markup for the issue list

### Example usage

See [instructions on adding or editing existing layouts](./Layouts#adding-or-editing-an-existing-layout)


## `ucf_pegasus_list_display_default_after`

Returns the "default" layout's closing markup for a Pegasus issue list.

### Parameters
- `$markup` _string_

    Existing HTML markup passed along by this filter hook

- `$items` _object|array_

    One or more feed items representing Pegasus issues

- `$args` _array_

    Arguments passed in to the `[ucf-pegasus-list]` shortcode

### Return

_string_: Closing HTML markup for the issue list

### Example usage

See [instructions on adding or editing existing layouts](./Layouts#adding-or-editing-an-existing-layout)

-----


## `ucf_pegasus_list_get_layouts`

Returns all registered layouts for the `[ucf-pegasus-list]` shortcode.

**If you've defined a custom layout for this shortcode, you should register it with this hook.**

### Parameters
- `$layouts` _array_

    Associative array of layout slugs (array keys) and their human-friendly names (array values)

### Return

_array_: Modified `$layouts` array

### Example usage

```php
function get_pegasus_list_layouts( $layouts ) {
    $layouts['mylayout'] = 'My Layout';
    return $layouts;
}

add_filter( 'ucf_pegasus_list_get_layouts', 'get_pegasus_list_layouts', 10, 1 );
```

