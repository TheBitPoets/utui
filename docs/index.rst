utui
=============

``utui`` is a small, dependency-free Python library for pure ASCII terminal rendering.
It targets Python 3.11+ on Windows and Linux without owning an event loop or application state.

.. image:: _static/images/three-panels-wide.svg
   :alt: Three ASCII panels arranged side by side in a wide terminal.
   :align: center

.. toctree::
   :maxdepth: 2
   :caption: Guides

   user-guide/index
   integration/index
   developer-guide/index
   architecture/index
   examples/index
   api/index

Repository governance is documented separately in
``docs/it/00-regole-operative.md`` because it is contributor policy rather than library usage.

Project positioning
-------------------

The repository also maintains an Italian `comparison with other Python TUI libraries
<https://github.com/TheBitPoets/utui/blob/master/docs/library-comparison.md>`__. It explains the
different scope of uTUI, Rich, Textual, Urwid, prompt_toolkit, asciimatics, PyTermGUI, and
cur_tools without adding a Markdown parser to the documentation toolchain.
