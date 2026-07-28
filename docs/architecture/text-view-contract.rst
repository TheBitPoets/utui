TextView long-text viewport contract
====================================

Status and motivation
---------------------

This is the design gate for issue `#61 <https://github.com/TheBitPoets/utui/issues/61>`__.
The ``2cornot2c`` student installer has a Diagnosis panel whose wrapped text can exceed its
viewport. ``Label`` has no vertical viewport, while ``ScrollView`` requires ``content_height``
before layout assigns the final width. ``TextView`` closes that generic measurement gap before
the v0.9 API freeze without importing installer data or behavior.

Ownership and compatibility
---------------------------

The application owns keys, commands, ``scroll_offset``, redraw timing, and persistence.
``TextView`` accepts no events, mutates no state, and never prints. It only computes an effective
offset for the current rectangle and draws through ``Canvas``.

The change is additive: ``TextView`` joins ``utui.__all__`` without changing existing names,
signatures, or behavior. ``Label``, ``ListView``, ``ScrollView``, layout, renderer, and terminal
responsibilities remain unchanged. Python 3.11+, Windows/Linux, ASCII fallback, optional ANSI,
and zero runtime dependencies remain mandatory.

Approved public surface
-----------------------

.. code-block:: python

   TextView(
       text: str,
       *,
       scroll_offset: int = 0,
       wrap: bool = True,
       show_scroll_indicators: bool = True,
       style: Style = PLAIN,
       width: int | None = None,
       height: int | None = None,
       min_width: int = 1,
       min_height: int = 1,
       max_width: int | None = None,
       max_height: int | None = None,
   )

   content_height(width: int) -> int
   maximum_scroll(width: int, viewport_height: int) -> int

Only ``text`` is positional. A negative requested offset raises ``ValueError``. Drawing clamps
the effective offset without modifying the field. The methods are pure; their ``width`` is the
complete assigned width, including any indicator gutter. Negative method dimensions raise
``ValueError``. ``content_height(0)`` and ``maximum_scroll(width, 0)`` return zero; otherwise the
maximum is ``max(0, content_height(width) - viewport_height)``.

Visual-line segmentation remains private. A public ``visual_lines`` method is rejected because
it exposes whitespace and word-breaking details without solving another consumer requirement.

Text measurement
----------------

CRLF, CR, and LF are normalized as logical newlines. Leading, repeated, and trailing separators
create empty rows. Empty text is one empty row at positive width. ANSI sequences are removed
before measurement and drawing; ``style`` is stored in canvas cells.

With ``wrap=True``, logical rows wrap at the effective text width using the current ``Label``
whitespace, long-word, and hyphen policy. With ``wrap=False``, every logical row occupies one
visual row and uses stable ellipsis truncation. Horizontal scrolling is absent. A private helper
may be shared with ``Label`` only when characterization tests prove byte-for-byte compatibility;
``TextView`` newline preservation must not change ``Label``.

Viewport and indicators
-----------------------

When indicators are enabled and width is at least two, the rightmost column is always a gutter.
This fixed reservation prevents wrapping and content height from changing with the offset. Width
one prioritizes text and suppresses indicators; width zero draws nothing.

The ASCII markers are ``^`` for hidden rows above and ``v`` for hidden rows below. In a one-row
viewport, ``|`` means both directions are hidden. For taller viewports, upper and lower markers
occupy the first and last gutter cells. Markers use ``style`` and never overwrite text. Mandatory
Unicode triangles and configurable marker characters are deferred because portable glyph width
and encoding cannot be inferred without expanding the API or adding dependencies.

Clipping and validation
-----------------------

Drawing is a no-op for an empty rectangle or no canvas intersection. A positive viewport is
filled with ``style`` before text and indicators are written, preserving blank-row backgrounds.
Measurement uses the assigned rectangle rather than its clipped intersection. Shared size-hint
validation applies unchanged.

Implementation verification
---------------------------

The later implementation PR must test and snapshot fitting text, width-dependent wrapping,
newlines and empty rows, empty text, long words, no-wrap ellipsis, all offset positions and
non-mutation, all indicator states, one-row/one-column/zero-size/clipped viewports, style, ANSI and
``no-color``, size validation, both measurement methods, public import, and the complete existing
suite on Windows and Linux.

Sphinx API reference, user/developer guides, an executable example, and a reproducible ASCII image
must show consumer-owned arrows, ``j``/``k``, PageUp/PageDown, offset updates, widget rebuilding,
and redraw requests. No application event loop enters the library.

Reversible and deferred decisions
---------------------------------

Before implementation, private helper placement and internal line storage remain reversible.
Optional markers or a public visual-line method can be proposed later. Once implemented,
constructor defaults, the gutter, markers, newline semantics, measurements, and validation become
observable contracts. Installer integration, commit pinning, persistence, commands, horizontal
scrolling, mandatory Unicode, mouse support, and library-owned navigation remain out of scope.
