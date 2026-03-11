(draftail_style_converters)=

# Draftail inline style converters

This guide explains how to register features that convert Draftail inline styles to and from the database HTML format, with a focus on styles that use the HTML `style="..."` attribute or custom wrapper elements. It builds on the concepts introduced in [](extending_the_draftail_editor) and [](rich_text_format_converters).

## How the conversion pipeline works

When a user edits rich text in the Draftail editor, the content is represented internally as Draft.js ContentState (a JSON structure). When the content is saved, it must be converted to an HTML-like format for database storage. When it is loaded back into the editor, the stored HTML must be converted back to ContentState.

Two converter directions are registered for every feature:

`from_database_format`
: Converts stored HTML into Draft.js ContentState. This mapping specifies which HTML elements (matched by CSS-like selectors) should be handled, and which handler class processes them.

`to_database_format`
: Converts Draft.js ContentState back to HTML for storage. For inline styles, this is configured via the `style_map` dictionary.

Both directions are registered together through `features.register_converter_rule('contentstate', feature_name, rule)`.

## Simple inline style: mapping to a plain HTML element

The simplest case maps a Draftail inline style type to a single HTML element. This is how the built-in `bold`, `italic`, `code`, and other features work.

### Example: a `<mark>` highlight feature

```python
from wagtail import hooks
import wagtail.admin.rich_text.editors.draftail.features as draftail_features
from wagtail.admin.rich_text.converters.html_to_contentstate import (
    InlineStyleElementHandler,
)


@hooks.register("register_rich_text_features")
def register_mark_feature(features):
    feature_name = "mark"
    type_ = "MARK"

    # Register the Draftail editor plugin (toolbar button).
    features.register_editor_plugin(
        "draftail",
        feature_name,
        draftail_features.InlineStyleFeature(
            {
                "type": type_,
                "label": "☆",
                "description": "Highlight",
            }
        ),
    )

    # Register the converter rule for ContentState <-> database HTML.
    features.register_converter_rule(
        "contentstate",
        feature_name,
        {
            "from_database_format": {
                # When loading from DB, convert <mark> tags into MARK inline styles.
                "mark": InlineStyleElementHandler(type_),
            },
            "to_database_format": {
                # When saving to DB, render MARK inline styles as <mark> tags.
                "style_map": {type_: "mark"},
            },
        },
    )
```

**What happens at each stage:**

| Direction | Input | Output |
|---|---|---|
| Editor -> DB | ContentState with `inlineStyleRanges: [{style: "MARK", ...}]` | `<p><mark>highlighted text</mark></p>` |
| DB -> Editor | `<p><mark>highlighted text</mark></p>` | ContentState with `inlineStyleRanges: [{style: "MARK", ...}]` |

### Multiple HTML tags mapping to the same style

Some styles can be represented by more than one HTML tag. For example, both `<b>` and `<strong>` should be treated as bold. You can register multiple selectors in `from_database_format`:

```python
features.register_converter_rule(
    "contentstate",
    "bold",
    {
        "from_database_format": {
            "b": InlineStyleElementHandler("BOLD"),
            "strong": InlineStyleElementHandler("BOLD"),
        },
        "to_database_format": {"style_map": {"BOLD": "b"}},
    },
)
```

The `to_database_format` side always produces a single canonical tag (`<b>` in this case), but both `<b>` and `<strong>` are recognized when reading from the database.

## Inline styles with HTML `style` attributes

When you need to store rich text inline styles as `style="..."` attributes on HTML elements (for example, text colour, font size, or background colour), the `style_map` value can be a dictionary or a callable function instead of a plain tag name string. This leverages the [draftjs_exporter](https://github.com/springload/draftjs_exporter) configuration format.

### Example: text colour feature using `style="color: ..."`

This example registers a feature that allows users to apply a specific text colour, stored in the database as a `<span>` with an inline `style` attribute.

```python
from draftjs_exporter.dom import DOM
from wagtail import hooks
import wagtail.admin.rich_text.editors.draftail.features as draftail_features
from wagtail.admin.rich_text.converters.html_to_contentstate import (
    InlineStyleElementHandler,
)


@hooks.register("register_rich_text_features")
def register_red_text_feature(features):
    feature_name = "red-text"
    type_ = "RED_TEXT"

    features.register_editor_plugin(
        "draftail",
        feature_name,
        draftail_features.InlineStyleFeature(
            {
                "type": type_,
                "label": "Red",
                "description": "Red text",
                "style": {"color": "red"},
            }
        ),
    )

    features.register_converter_rule(
        "contentstate",
        feature_name,
        {
            "from_database_format": {
                # Match <span> elements with a style attribute.
                "span[style]": InlineStyleElementHandler(type_),
            },
            "to_database_format": {
                "style_map": {
                    # Use a dict to specify the element and its props.
                    type_: {
                        "element": "span",
                        "props": {"style": "color: red;"},
                    },
                },
            },
        },
    )
```

**Database HTML output:**

```html
<p>This has <span style="color: red;">red text</span> in it.</p>
```

```{note}
The `"style"` key in the editor plugin configuration (the `InlineStyleFeature` control dict) controls how text appears *inside the editor*. The `"style_map"` in `to_database_format` controls how the text is stored in the *database*. These are independent — you should set both if you want consistent rendering.
```

### Example: background highlight with a custom class and inline style

```python
from wagtail import hooks
import wagtail.admin.rich_text.editors.draftail.features as draftail_features
from wagtail.admin.rich_text.converters.html_to_contentstate import (
    InlineStyleElementHandler,
)


@hooks.register("register_rich_text_features")
def register_yellow_highlight_feature(features):
    feature_name = "highlight"
    type_ = "HIGHLIGHT"

    features.register_editor_plugin(
        "draftail",
        feature_name,
        draftail_features.InlineStyleFeature(
            {
                "type": type_,
                "label": "H",
                "description": "Highlight",
                "style": {"backgroundColor": "#ffc"},
            }
        ),
    )

    features.register_converter_rule(
        "contentstate",
        feature_name,
        {
            "from_database_format": {
                "span[style]": InlineStyleElementHandler(type_),
            },
            "to_database_format": {
                "style_map": {
                    type_: {
                        "element": "span",
                        "props": {
                            "style": "background-color: #ffc;",
                            "class": "text-highlight",
                        },
                    },
                },
            },
        },
    )
```

**Database HTML output:**

```html
<p>Some <span style="background-color: #ffc;" class="text-highlight">highlighted</span> content.</p>
```

## Using callable functions in `style_map`

For maximum flexibility, the `style_map` value for a given type can be a callable (a function) instead of a string or dict. The function receives a `props` dictionary containing `children` (the rendered child content) and metadata about the inline style range, and must return a DOM element.

### Example: dynamic inline style rendering with a function

```python
from draftjs_exporter.dom import DOM
from wagtail import hooks
import wagtail.admin.rich_text.editors.draftail.features as draftail_features
from wagtail.admin.rich_text.converters.html_to_contentstate import (
    InlineStyleElementHandler,
)


def render_keyboard_style(props):
    """
    Render the KEYBOARD inline style as a <kbd> element with specific
    styling for database storage.
    """
    return DOM.create_element(
        "kbd",
        {
            "class": "keyboard-shortcut",
            "style": "font-family: monospace; padding: 2px 4px;",
        },
        props["children"],
    )


@hooks.register("register_rich_text_features")
def register_keyboard_feature(features):
    feature_name = "keyboard"
    type_ = "KEYBOARD"

    features.register_editor_plugin(
        "draftail",
        feature_name,
        draftail_features.InlineStyleFeature(
            {
                "type": type_,
                "label": "⌘",
                "description": "Keyboard shortcut",
                "style": {"fontFamily": "monospace", "padding": "2px 4px"},
            }
        ),
    )

    features.register_converter_rule(
        "contentstate",
        feature_name,
        {
            "from_database_format": {
                "kbd": InlineStyleElementHandler(type_),
            },
            "to_database_format": {
                # Use a function for full control over the rendered output.
                "style_map": {type_: render_keyboard_style},
            },
        },
    )
```

**Database HTML output:**

```html
<p>Press <kbd class="keyboard-shortcut" style="font-family: monospace; padding: 2px 4px;">Ctrl+S</kbd> to save.</p>
```

## Handling multiple inline style features with `style` attributes

When registering multiple features that all store their output using `<span style="...">`, you need to be careful with the `from_database_format` selectors. The selector `span[style]` will match *any* `<span>` with a `style` attribute, so if you have multiple such features, they will conflict.

### Approach 1: Use `data-` attributes to distinguish features

A more robust pattern is to use a `data-` attribute to distinguish between different inline style features:

```python
from draftjs_exporter.dom import DOM
from wagtail import hooks
import wagtail.admin.rich_text.editors.draftail.features as draftail_features
from wagtail.admin.rich_text.converters.html_to_contentstate import (
    InlineStyleElementHandler,
)


def red_text_decorator(props):
    return DOM.create_element(
        "span",
        {"data-style": "red-text", "style": "color: red;"},
        props["children"],
    )


def blue_text_decorator(props):
    return DOM.create_element(
        "span",
        {"data-style": "blue-text", "style": "color: blue;"},
        props["children"],
    )


@hooks.register("register_rich_text_features")
def register_colour_features(features):
    # Red text
    features.register_editor_plugin(
        "draftail",
        "red-text",
        draftail_features.InlineStyleFeature(
            {
                "type": "RED_TEXT",
                "label": "R",
                "description": "Red text",
                "style": {"color": "red"},
            }
        ),
    )

    features.register_converter_rule(
        "contentstate",
        "red-text",
        {
            "from_database_format": {
                'span[data-style="red-text"]': InlineStyleElementHandler("RED_TEXT"),
            },
            "to_database_format": {
                "style_map": {"RED_TEXT": red_text_decorator},
            },
        },
    )

    # Blue text
    features.register_editor_plugin(
        "draftail",
        "blue-text",
        draftail_features.InlineStyleFeature(
            {
                "type": "BLUE_TEXT",
                "label": "B",
                "description": "Blue text",
                "style": {"color": "blue"},
            }
        ),
    )

    features.register_converter_rule(
        "contentstate",
        "blue-text",
        {
            "from_database_format": {
                'span[data-style="blue-text"]': InlineStyleElementHandler("BLUE_TEXT"),
            },
            "to_database_format": {
                "style_map": {"BLUE_TEXT": blue_text_decorator},
            },
        },
    )
```

The selectors `span[data-style="red-text"]` and `span[data-style="blue-text"]` are specific enough to avoid conflicts.

### Approach 2: Use distinct HTML elements

Another approach is to use different wrapper elements for each feature:

```python
features.register_converter_rule(
    "contentstate",
    "red-text",
    {
        "from_database_format": {
            "span[class=red-text]": InlineStyleElementHandler("RED_TEXT"),
        },
        "to_database_format": {
            "style_map": {
                "RED_TEXT": {
                    "element": "span",
                    "props": {"class": "red-text", "style": "color: red;"},
                },
            },
        },
    },
)
```

## Understanding the `from_database_format` selectors

The `from_database_format` dictionary keys use CSS-like selectors supported by `HTMLRuleset`. The following forms are available:

| Selector form | Example | Matches |
|---|---|---|
| `tag` | `"b"` | Any `<b>` element |
| `tag[attr]` | `"span[style]"` | Any `<span>` with a `style` attribute |
| `tag[attr="value"]` | `'span[data-style="red"]'` | `<span>` with `data-style="red"` |

More specific selectors (those with attribute checks) take priority over less specific ones.

## Understanding the `to_database_format` `style_map` values

The `style_map` dictionary maps Draft.js inline style type strings to one of three kinds of values:

| Value type | Example | Output |
|---|---|---|
| String (tag name) | `"b"` | `<b>text</b>` |
| Dict | `{"element": "span", "props": {"style": "color: red;"}}` | `<span style="color: red;">text</span>` |
| Callable | `my_decorator_function` | Whatever DOM element the function returns |

### Dict format reference

When using a dict, the following keys are recognized:

`element` (required)
: The HTML tag name, or a callable that receives `props` and returns a DOM element.

`props` (optional)
: A dictionary of HTML attributes to set on the element. This is where `style`, `class`, and `data-` attributes go.

### Callable format reference

When using a callable, the function signature is:

```python
def my_style_decorator(props):
    # props["children"] - the rendered child content
    # props["inline_style_range"] - dict with "style" key (the Draft.js type name)
    # props["block"] - the current block dict
    # props["blocks"] - list of all blocks
    return DOM.create_element("tag", {"attr": "value"}, props["children"])
```

The function must return a value from `DOM.create_element()`.

## Complete example: font size feature

This comprehensive example brings all the concepts together by implementing a font size feature that stores the size as an inline `style` attribute.

```python
from draftjs_exporter.dom import DOM
from wagtail import hooks
import wagtail.admin.rich_text.editors.draftail.features as draftail_features
from wagtail.admin.rich_text.converters.html_to_contentstate import (
    InlineStyleElementHandler,
)


def small_text_decorator(props):
    return DOM.create_element(
        "span",
        {"data-text-size": "small", "style": "font-size: 0.85em;"},
        props["children"],
    )


def large_text_decorator(props):
    return DOM.create_element(
        "span",
        {"data-text-size": "large", "style": "font-size: 1.25em;"},
        props["children"],
    )


@hooks.register("register_rich_text_features")
def register_text_size_features(features):
    # Small text
    features.register_editor_plugin(
        "draftail",
        "small-text",
        draftail_features.InlineStyleFeature(
            {
                "type": "SMALL_TEXT",
                "label": "S",
                "description": "Small text",
                "style": {"fontSize": "0.85em"},
            }
        ),
    )

    features.register_converter_rule(
        "contentstate",
        "small-text",
        {
            "from_database_format": {
                'span[data-text-size="small"]': InlineStyleElementHandler(
                    "SMALL_TEXT"
                ),
            },
            "to_database_format": {
                "style_map": {"SMALL_TEXT": small_text_decorator},
            },
        },
    )

    # Large text
    features.register_editor_plugin(
        "draftail",
        "large-text",
        draftail_features.InlineStyleFeature(
            {
                "type": "LARGE_TEXT",
                "label": "L",
                "description": "Large text",
                "style": {"fontSize": "1.25em"},
            }
        ),
    )

    features.register_converter_rule(
        "contentstate",
        "large-text",
        {
            "from_database_format": {
                'span[data-text-size="large"]': InlineStyleElementHandler(
                    "LARGE_TEXT"
                ),
            },
            "to_database_format": {
                "style_map": {"LARGE_TEXT": large_text_decorator},
            },
        },
    )

    # Optionally add to default features
    features.default_features.append("small-text")
    features.default_features.append("large-text")
```

**Database HTML for small text:**

```html
<p>Here is some <span data-text-size="small" style="font-size: 0.85em;">smaller text</span> in context.</p>
```

**Database HTML for large text:**

```html
<p>Here is some <span data-text-size="large" style="font-size: 1.25em;">larger text</span> in context.</p>
```

## Summary of key imports

```python
# Draftail editor feature types
import wagtail.admin.rich_text.editors.draftail.features as draftail_features
# draftail_features.InlineStyleFeature - for inline style toolbar buttons

# Converter handlers (DB HTML -> ContentState)
from wagtail.admin.rich_text.converters.html_to_contentstate import (
    InlineStyleElementHandler,  # for inline styles like bold, italic
)

# DOM creation (ContentState -> DB HTML) via draftjs_exporter
from draftjs_exporter.dom import DOM
# DOM.create_element("tag", {attrs}, children) - used in callable decorators

# Hook registration
from wagtail import hooks
```

## Related topics

- [](extending_the_draftail_editor) — Full guide to extending the Draftail editor with inline styles, blocks, and entities.
- [](rich_text_format_converters) — How format converters and the feature registry work.
- [Draft.js exporter documentation](https://github.com/springload/draftjs_exporter) — The Python library that powers ContentState-to-HTML conversion.
- [Draftail formatting options](https://www.draftail.org/docs/formatting-options) — Client-side editor configuration reference.
