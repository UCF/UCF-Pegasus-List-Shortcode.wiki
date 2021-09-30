This plugin includes the `[ucf-pegasus-list]` [shortcode](https://codex.wordpress.org/shortcode), described below, which you can add to your post content to display issues of Pegasus Magazine dynamically.


## `[ucf-pegasus-list]`

Displays a list of recent issues of Pegasus Magazine.  The [[default layout|Layouts]] for each list item includes a link to the issue's cover story.

Customize what gets shown when no issues can be retrieved by including custom content within the shortcode's opening and closing tags.

### Attributes

<table>
    <thead>
        <th>Name</th>
        <th>Description</th>
        <th>Default</th>
    </thead>
    <tbody>
        <tr>
            <td>layout</td>
            <td>The <a href="./Layouts">layout</a> to display the issue list with.</td>
            <td>default</td>
        </tr>
        <tr>
            <td>title</td>
            <td>Text to display in a heading above the list.  Set this to a blank value to omit the heading.</td>
            <td>UCF Pegasus Issues</td>
        </tr>
        <tr>
            <td>feed_url</td>
            <td>Allows the base URL for the Pegasus issue feed to be overidden.</td>
            <td>(Uses "Pegasus API URL" <a href="./Settings">plugin setting</a>)</td>
        </tr>
        <tr>
            <td>limit</td>
            <td>The number of issues to display.</td>
            <td>(Uses "Issue Display Limit" <a href="./Settings">plugin setting</a>)</td>
        </tr>
        <tr>
            <td>offset</td>
            <td>The number of issues to skip in the feed.  For example, set to 1 to skip the first issue.</td>
            <td>0</td>
        </tr>
    </tbody>
</table>

### Examples

- Basic usage

  ```html
  [ucf-pegasus-list]No issues found.[/ucf-pegasus-list]
  ```

- Display the latest issue

  ```html
  [ucf-pegasus-list limit="1"]No issue found.[/ucf-pegasus-list]
  ```

- Display the 2nd and 3rd most recent issues only

  ```html
  [ucf-pegasus-list limit="2" offset="1"]No issues found.[/ucf-pegasus-list]
  ```

- Omit the heading above the list

  ```html
  [ucf-pegasus-list title=""]No issues found.[/ucf-pegasus-list]
  ```
