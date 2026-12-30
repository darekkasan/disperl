# Components

Builders for buttons, select menus, message layouts, and modals. Return values
are hash references ready to pass to the Discord API.

```perl
use Disperl::Components qw(
    action_row button string_select
    user_select role_select mentionable_select channel_select
    text_input label modal
    components_v2_flag
    container section text_display thumbnail media_gallery file separator
    collapsible overflow_menu menu_action_item
    file_upload radio_group checkbox_group checkbox color_picker
);
```

## Table of contents

- [Action Row](#action-row)
- [Buttons](#buttons)
- [Select menus](#select-menus)
- [Components V2](#components-v2)
- [Media](#media)
- [Section and Container](#section-and-container)
- [Collapsible and Overflow Menu](#collapsible-and-overflow-menu)
- [Modals](#modals)
- [Modal V2](#modal-v2)
- [Related pages](#related-pages)

## Action Row

```perl
action_row(@components)
```

- Packs 1–5 components into one row (`type => 1`)
- 0 or 6+ components `die`

## Buttons

```perl
button(style => 'success', label => 'Yes', custom_id => 'poll:yes')
button(style => 'link', label => 'GitHub', url => 'https://github.com/...')
```

| Argument | Description |
|---|---|
| `style` | The table below. Numbers work too. Defaults to `primary` |
| `label` | Display text |
| `custom_id` | ID returned on click (required except links) |
| `url` | Link target for link buttons (required when `style => 'link'`) |
| `emoji` | `{ name => '...', id => '...' }` |
| `disabled` | Disable the button |

| `style` | Numeric |
|---|---|
| `primary` | 1 |
| `secondary` | 2 |
| `success` | 3 |
| `danger` | 4 |
| `link` | 5 |
| `premium` | 6 |

- Link buttons need `url` instead of `custom_id` (if both are given, `url` wins)
- With none of `label` / `emoji` / `url`, it `die`s

## Select menus

```perl
string_select(
    custom_id   => 'pick',
    placeholder => 'choose one',
    options     => [
        { label => 'A', value => 'a' },
        { label => 'B', value => 'b', description => 'with description' },
    ],
)
```

| Function | type | Description |
|---|---|---|
| `string_select(%args)` | 3 | `options` required |
| `user_select(%args)` | 5 | Pick users |
| `role_select(%args)` | 6 | Pick roles |
| `mentionable_select(%args)` | 7 | Pick users / roles |
| `channel_select(%args)` | 8 | Pick channels; `channel_types` allowed |

Shared arguments:

| Argument | Description |
|---|---|
| `custom_id` | (required) ID returned on selection |
| `placeholder` | Display when nothing is selected |
| `min_values` / `max_values` | Range of selection counts |
| `required` | Whether it is required |
| `disabled` | Disable |
| `channel_types` | For `channel_select`. Array of channel types |

Elements of `string_select`'s `options`:

| Key | Description |
|---|---|
| `label` | (required) Display text |
| `value` | (required) Value returned on selection |
| `description` | Extra description |
| `emoji` | `{ name, id }` |
| `default` | Preselect |

## Components V2

Components V2 lets you freely lay out text, images, files, and buttons. Send
the message with `components_v2_flag()` (`1 << 15`).

```perl
use Disperl::Components qw(components_v2_flag container text_display separator);

$client->send_message($channel_id, undef, {
    flags      => components_v2_flag(),
    components => [
        container(
            accent_color => '#5865F2',
            components   => [
                text_display(content => '# Announcement'),
                separator(),
                text_display(content => 'the body'),
            ],
        ),
    ],
});
```

> **Note**: V2-flagged messages cannot use `content` or `embeds`
> (`send_message` dies locally). Use `text_display` for text.

### `text_display(%args)` (type 10)

| Argument | Description |
|---|---|
| `content` | (required) Markdown allowed, up to 4000 chars |
| `id` | Optional identifier |

Mentions and emoji work too.

### `separator(%args)` (type 14)

| Argument | Description |
|---|---|
| `divider` | Draw a divider line (default true) |
| `spacing` | `1` (small) / `2` (large). Default 1 |

## Media

Media is specified with `url` (or `media => { url => ... }`). Use an external
URL, or reference an uploaded attachment as `attachment://filename`.

### `thumbnail(%args)` (type 11)

A small image used as a Section accessory.

| Argument | Description |
|---|---|
| `url` / `media` | (required) Image URL |
| `description` | alt text (up to 1024 chars) |
| `spoiler` | Mark as spoiler |
| `size` | Display size: `large_responsive` (0) / `large` (1) / `medium_responsive` (2) / `medium` (3) / `small` (4). Defaults to `large_responsive` |

### `media_gallery(%args)` (type 12)

Lays out 1–10 media items.

```perl
media_gallery(
    items => [
        { url => 'https://example.com/1.png', description => 'first' },
        { url => 'https://example.com/2.png', spoiler => 1 },
    ],
)
```

### `file(%args)` (type 13)

Displays an attached file. Only `attachment://` is allowed.

```perl
file(url => 'attachment://manual.pdf', spoiler => 1)
```

## Section and Container

### `section(%args)` (type 9)

1–3 text displays plus a button or thumbnail.

```perl
section(
    components => [
        text_display(content => '# Title'),
        text_display(content => 'description'),
    ],
    accessory => thumbnail(url => 'https://example.com/a.png'),
);
```

| Argument | Description |
|---|---|
| `components` | (required) 1–3 `text_display` |
| `accessory` | (required) a `button` / `thumbnail` / `overflow_menu` |

### `container(%args)` (type 17)

Groups elements and can add an accent-colored stripe.

| Argument | Description |
|---|---|
| `components` | (required) `action_row` / `text_display` / `section` / `media_gallery` / `file` / `separator` / `collapsible` |
| `accent_color` | `#RRGGBB` / `0xRRGGBB` / integer (0–16777215) |
| `spoiler` | Mark as spoiler |

## Collapsible and Overflow Menu

### `collapsible(%args)` (type 24)

A layout that shows items collapsed and expandable. Place it at the top level or
inside a Container. Expanding and collapsing happens on the client and sends no
interaction.

```perl
collapsible(items => [
    {
        label       => 'Changes',
        description => 'the details',
        expanded    => 1,
        components  => [ text_display(content => 'v0.2.2 is out') ],
    },
    { label => 'Older changes', components => [ text_display(content => '...') ] },
])
```

| Argument | Description |
|---|---|
| `items` | (required) 1 to 10 items |
| `id` | Optional identifier |

Item fields:

| Key | Description |
|---|---|
| `label` | (required) Item name. Up to 100 chars |
| `description` | Extra description. Up to 100 chars |
| `expanded` | Start expanded (defaults to false) |
| `components` | (required) Shown when expanded: `action_row` / `section` / `text_display` / `media_gallery` / `file` / `separator` |

### `overflow_menu(%args)` (type 25)

A menu that looks like a button. Place it in an Action Row or as a Section
`accessory`. Clicking an item sends an interaction (except links).

```perl
action_row(
    button(label => 'Vote', custom_id => 'vote'),
    overflow_menu(groups => [
        { label => 'Actions', components => [
            menu_action_item(label => 'Rename', custom_id => 'rename'),
            menu_action_item(label => 'Delete', custom_id => 'del', style => 'danger'),
            menu_action_item(label => 'GitHub', style => 'link', url => 'https://github.com/'),
        ] },
    ]),
)
```

| Argument | Description |
|---|---|
| `groups` | (required) 1 to 8 groups; at most 8 items across all groups |
| `id` | Optional identifier |

Group fields:

| Key | Description |
|---|---|
| `label` | Group header. Up to 80 chars |
| `components` | (required) 1 to 8 menu action items |

### `menu_action_item(%args)` (type 26)

A single item of an Overflow Menu.

| Argument | Description |
|---|---|
| `label` | (required) Display text. Up to 80 chars |
| `custom_id` | ID returned on click (required except for links) |
| `style` | `default` (1) / `danger` (2) / `link` (3). Numbers work too. Defaults to `default` |
| `url` | Link target (required for `style => 'link'`) |
| `description` | Extra description. Up to 100 chars |
| `emoji` | `{ name, id }` |
| `disabled` | Disabled state |

- Non-link items require `custom_id` and cannot take `url`
- Link items require `url` and cannot take `custom_id` (clicking sends no interaction)

## Modals

A modal wraps input fields in `label` (type 18). Put text inputs inside a
`label` (Text Input inside an Action Row is deprecated).

```perl
my $form = modal(
    title      => 'Contact',
    custom_id  => 'contact',
    components => [
        label(
            label     => 'Name',
            component => text_input(custom_id => 'name', max_length => 80),
        ),
        label(
            label       => 'Body',
            description => 'up to 4000 chars',
            component   => text_input(
                custom_id => 'body', style => 'paragraph', required => 1,
            ),
        ),
    ],
);
```

### `text_input(%args)`

| Argument | Description |
|---|---|
| `custom_id` | (required) Input field ID |
| `style` | `short` (1) / `paragraph` (2). Default `short` |
| `placeholder` | Display when empty |
| `value` | Initial value |
| `min_length` / `max_length` | 0–4000. `min_length <= max_length` |
| `required` | Whether required |
| `label` | For the legacy (Action Row) form. Not needed with `label()` |

### `label(%args)`

| Argument | Description |
|---|---|
| `label` | (required) Field name. Up to 45 chars |
| `component` | (required) The wrapped component (hash) |
| `description` | Extra description. Up to 100 chars |

Allowed in `component`: Text Input, each select, File Upload, Radio Group,
Checkbox Group, Checkbox, and Color Picker.

### `modal(%args)`

| Argument | Description |
|---|---|
| `title` | (required) Modal title |
| `custom_id` | (required) ID returned on submit |
| `components` | (required) Non-empty array of `label` etc. (`text_display` also allowed) |

Submit with `reply_modal($id, $token, $form)`. See
[Interactions](interactions.md) for details.

## Modal V2

Modals also support file uploads and choice-based inputs. All of them go
inside a `label`.

### `file_upload(%args)` (type 19)

```perl
label(
    label     => 'Attachments',
    component => file_upload(
        custom_id  => 'files',
        min_values => 1,
        max_values => 3,
        file_types => [ 'image', '.pdf' ],
    ),
)
```

| Argument | Description |
|---|---|
| `custom_id` | (required) Input field ID |
| `min_values` | 0–10 (default 1; keep it at 1+ if `required`) |
| `max_values` | 1–10 |
| `required` | Whether required (default true) |
| `file_types` | `image` / `video` / `audio` / `.pdf` etc. Up to 10 |

### `radio_group(%args)` (type 21)

Pick exactly one option.

```perl
label(
    label     => 'Class',
    component => radio_group(
        custom_id => 'class',
        options   => [
            { value => 'warrior', label => 'Warrior', description => 'strong' },
            { value => 'rogue',   label => 'Rogue',   default   => 1 },
        ],
    ),
)
```

| Argument | Description |
|---|---|
| `custom_id` | (required) Input field ID |
| `options` | (required) 2–10 options |
| `required` | Whether required (default true) |

### `checkbox_group(%args)` (type 22)

Checkboxes allowing multiple selections.

| Argument | Description |
|---|---|
| `custom_id` | (required) Input field ID |
| `options` | (required) 1–10 options |
| `min_values` / `max_values` | Selection range (0–10 / 1–10) |
| `required` | Whether required (default true) |

### `checkbox(%args)` (type 23)

A single yes/no checkbox.

| Argument | Description |
|---|---|
| `custom_id` | (required) Input field ID |
| `default` | Checked initially? |

### `color_picker(%args)` (type 28)

An input that lets the user pick a color. The value arrives as an RGB integer
(0 to 16777215).

```perl
label(
    label     => 'Theme color',
    component => color_picker(custom_id => 'color', default => '#5865F2'),
)
```

| Argument | Description |
|---|---|
| `custom_id` | (required) Input field ID |
| `default` | Initial color. `#RRGGBB` / `0xRRGGBB` / integer |
| `required` | Whether a color is required (defaults to true) |

Option elements (shared by Radio / Checkbox Group):

| Key | Description |
|---|---|
| `value` | (required) Value returned on selection. Up to 100 chars |
| `label` | (required) Display text. Up to 100 chars |
| `description` | Extra description. Up to 100 chars |
| `default` | Preselect |

## Related pages

- [Interactions](interactions.md)
- [Messages](messages.md)
- [Limits](limits.md)
