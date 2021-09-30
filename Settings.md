## Navigation
- [General Settings](#{{general-settings}})
- [Cache Settings](#{{cache-settings}})

-----

## General Settings

### Pegasus Website URL
**Default**: https://www.ucf.edu/pegasus/

The URL to the Pegasus Magazine website.  Generally shouldn't be changed except for development purposes.

### Pegasus API URL

**Default**: https://www.ucf.edu/pegasus/wp-json/wp/v2/

The URL to the Pegasus Magazine website's JSON API.  Generally shouldn't be changed except for development purposes.

### Issue Display Limit (Default)

**Default**: 5

The number of issues to display by default when using the [[ucf-pegasus-list] shortcode](Shortcode).

-----

## Cache Settings

### Cache Issue Feed
**Default**: `true` (checked)

If checked, retrieved issue feed data will be cached as [[transient data|https://developer.wordpress.org/apis/handbook/transients/]] for the amount of time specified in the "Cache Expiration" setting.  If left unchecked, data will be retrieved fresh on every page load.  We recommend leaving this checked except for debugging purposes.

### Cache Expiration

**Default**: 3

The amount of time, in hours, that issue feeds will be cached before fresh data is retrieved again.
