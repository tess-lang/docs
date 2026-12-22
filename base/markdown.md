# Module `/markdown`

Freestanding CommonMark and GitHub Flavored Markdown (GFM) to HTML and TOC renderer (`/markdown/*`).

Supports headings with GitHub-compatible deduplicated anchor slugs, table of contents generation,
fenced and indented code blocks with fence metadata (`lang`, `title`, `noplay`, `output`/`preview`),
nested lists and blockquotes, GFM pipe tables with column alignment, strikethrough, inline and
reference links, images, autolinks, code spans, emphasis, backslash escapes, and raw HTML.

| Item | Kind | Summary |
| --- | --- | --- |
| [`FenceMeta`](#fencemeta) | Type | Parsed fenced code block info string metadata (`lang`, `title`, `noplay`, and `preview`). |
| [`RenderOptions`](#renderoptions) | Type | Configuration options controlling Markdown-to-HTML and table of contents rendering. |
| [`RenderedDoc`](#rendereddoc) | Type | Rendered HTML document and optional table of contents HTML. |
| [`appendAttrEscaped`](#appendattrescaped) | Function | Append `text` into `out` with HTML attribute characters (`&`, `<`, `>`, `"`) escaped. |
| [`appendHtmlEscaped`](#appendhtmlescaped) | Function | Append `text` into `out` with HTML text characters (`&`, `<`, `>`) escaped. |
| [`decodeHtml`](#decodehtml) | Function | Decode basic HTML entities (`&lt;`, `&gt;`, `&quot;`, `&amp;`) into a newly allocated buffer in `R`. |
| [`escapeAttr`](#escapeattr) | Function | Return an HTML-attribute-escaped copy of `text` allocated in region `R`. |
| [`escapeHtml`](#escapehtml) | Function | Return an HTML-escaped copy of `text` allocated in region `R`. |
| [`makeSlug`](#makeslug) | Function | Compute a URL-safe heading anchor slug from plain heading text. |
| [`parseFenceInfo`](#parsefenceinfo) | Function | Parse a fenced code block info string into language, optional `title=...`, `noplay`, and `preview` flags. |
| [`render`](#render) | Function | Render CommonMark + GFM Markdown source `src` into HTML and an optional TOC list. |
| [`renderHtml`](#renderhtml) | Function | Render CommonMark + GFM Markdown source `src` to HTML using default options. |

## Types

### `FenceMeta`

```tess
FenceMeta : fun R: Region -> Type
```

Parsed fenced code block info string metadata (`lang`, `title`, `noplay`, and `preview`).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.lang` | `ArrayList R U8` | Primary language identifier (first token of the fence info string). |
| `.title` | `ArrayList R U8` | Optional `title=...` attribute value. |
| `.noplay` | `Bool` | Whether the fence carries a `noplay`, `snippet`, or `norun` marker. |
| `.preview` | `Bool` | Whether the fence carries an `output` or `preview` marker (and not `noplay`). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (FenceMeta R) -> () with [/mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, Alloc R]` | Release all heap buffers owned by this `FenceMeta`. |

### `RenderOptions`

```tess
RenderOptions = RenderOptions
```

Configuration options controlling Markdown-to-HTML and table of contents rendering.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.toc_depth` | `USize` | Maximum heading level included in the generated TOC (`0` disables TOC; `2`..`6` includes `h2`..`hN`). |
| `.external_links_blank` | `Bool` | Add `target="_blank" rel="noopener noreferrer"` to external `http://` and `https://` links. |
| `.allow_raw_html` | `Bool` | Pass raw HTML blocks and inline HTML tags through verbatim. |
| `.default_noplay` | `Bool` | Mark all fenced code blocks with `data-noplay="true"` by default. |
| `.table_wrap_class` | `ptr 'Constant slice U8` | CSS class applied to the wrapper `<div>` around GFM tables. |
| `.table_class` | `ptr 'Constant slice U8` | CSS class applied to GFM `<table>` elements. |
| `.code_pre_class` | `ptr 'Constant slice U8` | CSS class applied to `<pre>` code block containers. |
| `.toc_list_class` | `ptr 'Constant slice U8` | CSS class applied to the generated TOC `<ul>` list. |

### `RenderedDoc`

```tess
RenderedDoc : fun R: Region -> Type
```

Rendered HTML document and optional table of contents HTML.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.html` | `ArrayList R U8` | Rendered HTML body. |
| `.toc` | `ArrayList R U8` | Rendered TOC `<ul ...>...</ul>` fragment (empty when `toc_depth == 0`). |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `deinit` | `fun $Rs: Region, self: ptr Rs (RenderedDoc R) -> () with [/mem/Read R, /mem/Write R, /mem/Write Rs, /mem/Read Rs, Alloc R]` | Release all heap buffers owned by this `RenderedDoc`. |

## Functions

### `appendAttrEscaped`

```tess
appendAttrEscaped : fun
    $Ro: Region
    $R: Region
    out: ptr Ro (ArrayList R U8)
    $Rs: Region
    text: ptr Rs slice U8
-> ()
    with [
        /ctrl/Err
        /mem/Read Rs
        /mem/Write Ro
        /mem/Read Ro
        /mem/Read R
        /mem/Write R
        Alloc R
    ]
```

Append `text` into `out` with HTML attribute characters (`&`, `<`, `>`, `"`) escaped.

### `appendHtmlEscaped`

```tess
appendHtmlEscaped : fun
    $Ro: Region
    $R: Region
    out: ptr Ro (ArrayList R U8)
    $Rs: Region
    text: ptr Rs slice U8
-> ()
    with [
        /ctrl/Err
        /mem/Read Rs
        /mem/Write Ro
        /mem/Read Ro
        /mem/Read R
        /mem/Write R
        Alloc R
    ]
```

Append `text` into `out` with HTML text characters (`&`, `<`, `>`) escaped.

### `decodeHtml`

```tess
decodeHtml : fun R: Region, $Rs: Region, text: ptr Rs slice U8 -> ArrayList R U8
    with [/ctrl/Err, /mem/Write R, /mem/Read R, /mem/Read Rs, Alloc R]
```

Decode basic HTML entities (`&lt;`, `&gt;`, `&quot;`, `&amp;`) into a newly allocated buffer in `R`.

### `escapeAttr`

```tess
escapeAttr : fun R: Region, $Rs: Region, text: ptr Rs slice U8 -> ArrayList R U8
    with [/ctrl/Err, /mem/Write R, /mem/Read R, /mem/Read Rs, Alloc R]
```

Return an HTML-attribute-escaped copy of `text` allocated in region `R`.

### `escapeHtml`

```tess
escapeHtml : fun R: Region, $Rs: Region, text: ptr Rs slice U8 -> ArrayList R U8
    with [/ctrl/Err, /mem/Write R, /mem/Read R, /mem/Read Rs, Alloc R]
```

Return an HTML-escaped copy of `text` allocated in region `R`.

### `makeSlug`

```tess
makeSlug : fun R: Region, $Rs: Region, text: ptr Rs slice U8 -> ArrayList R U8
    with [/ctrl/Err, /mem/Write R, /mem/Read R, /mem/Read Rs, Alloc R]
```

Compute a URL-safe heading anchor slug from plain heading text.

### `parseFenceInfo`

```tess
parseFenceInfo : fun
    R: Region
    $Ri: Region
    info: ptr Ri slice U8
-> FenceMeta R
    with [/ctrl/Err, /mem/Write R, /mem/Read R, /mem/Read Ri, Alloc R]
```

Parse a fenced code block info string into language, optional `title=...`, `noplay`, and `preview` flags.

### `render`

```tess
render : fun
    R: Region
    $Rs: Region
    src: ptr Rs slice U8
    opts: RenderOptions
-> RenderedDoc R
    with [/ctrl/Err, /mem/Write R, /mem/Read R, /mem/Read Rs, Alloc R]
```

Render CommonMark + GFM Markdown source `src` into HTML and an optional TOC list.

### `renderHtml`

```tess
renderHtml : fun R: Region, $Rs: Region, src: ptr Rs slice U8 -> ArrayList R U8
    with [/ctrl/Err, /mem/Write R, /mem/Read R, /mem/Read Rs, Alloc R]
```

Render CommonMark + GFM Markdown source `src` to HTML using default options.

