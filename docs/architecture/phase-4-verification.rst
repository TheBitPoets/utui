Phase 4 integration verification
================================

This page is the versioned evidence index for Phase 4 child issue `#49
<https://github.com/TheBitPoets/utui/issues/49>`_ under parent issue `#25
<https://github.com/TheBitPoets/utui/issues/25>`_. It records library-side evidence
without turning the reference adapter, fixture schema, or student-domain vocabulary into public
API.

Provenance
----------

The evidence baseline is:

* Phase 4 contract approval in PR `#44
  <https://github.com/TheBitPoets/utui/pull/44>`_;
* reference adapter and neutral fixtures in PR `#46
  <https://github.com/TheBitPoets/utui/pull/46>`_;
* complete reference-adapter behavior matrix in PR `#48
  <https://github.com/TheBitPoets/utui/pull/48>`_;
* Sphinx integration guidance and the initial evidence index in PR `#50
  <https://github.com/TheBitPoets/utui/pull/50>`_;
* merged library baseline ``dbc36eabbb47562a2977597da833e092dec9f2b4``;
* synthetic fixture revision ``phase4-v2``; and
* hard-rename completion in PR `#57 <https://github.com/TheBitPoets/utui/pull/57>`_ and merge
  ``c38ec96c865f9ee4d2f20abaf63482d7930050fa``.

The earlier read-only consumer compatibility baseline
``7a538d2edd1dca44c8f062888f508845f3441f1c`` identifies what was inspected when the contract was
designed; it is not the final integration result. The completed evidence below comes from the
separately owned consumer repository. The library test suite never imports, checks out, or vendors
that repository.

Library evidence matrix
-----------------------

.. list-table:: Phase 4 library-side evidence
   :header-rows: 1
   :widths: 19 20 24 25 12

   * - Capability
     - Contract or source
     - Deterministic evidence
     - Guide or execution path
     - Status
   * - Ten neutral sections, stable identities, and unavailable placeholders
     - :doc:`Adapter contract <phase-4-adapter-contracts>`;
       ``examples/student_dashboard_fixtures.py``
     - ``tests/test_student_dashboard_adapter.py``;
       ``tests/test_student_dashboard_evidence.py``
     - :doc:`Sphinx integration guide <../integration/index>`
       (``docs/integration/index.rst``);
       ``examples/student_dashboard_adapter.py``
     - Automated PASS
   * - Persisted ``orientation``, ``order``, ``left_width``, ``collapsed``, and ``focus``
       translation
     - :doc:`Adapter contract <phase-4-adapter-contracts>`;
       ``examples/student_dashboard_adapter.py``
     - Allocation boundaries at widths 89, 90, and 100 with requested widths 36, 62, and 120 in
       ``tests/test_student_dashboard_evidence.py``
     - :doc:`Sphinx integration guide <../integration/index>`
     - Automated PASS
   * - Wide, vertical, narrow, and tiny ASCII composition
     - ``examples/student_dashboard_adapter.py``
     - Exact frames, clipping, ellipsis, ordering, and visible-width checks in
       ``tests/test_student_dashboard_adapter.py`` and
       ``tests/test_student_dashboard_evidence.py``
     - :doc:`Examples guide <../examples/index>` (``docs/examples/index.rst``);
       ``docs/_static/images/student-dashboard-wide.svg``;
       ``docs/_static/images/student-dashboard-narrow.svg``;
       executable ``--no-color`` reference frame
     - Automated PASS
   * - ANSI and ``no-color`` geometry
     - :doc:`Adapter contract <phase-4-adapter-contracts>`
     - Library-owned color and caller-supplied ANSI text checks in
       ``tests/test_student_dashboard_adapter.py`` and
       ``tests/test_student_dashboard_evidence.py``
     - :doc:`Developer guide <../developer-guide/index>`
       (``docs/developer-guide/index.rst``)
     - Automated PASS
   * - Caller-owned focus, collapse, scrolling, and selection
     - ``examples/student_dashboard_fixtures.py``;
       ``examples/student_dashboard_adapter.py``
     - Every focused and collapsed section plus first, middle, and out-of-range viewport inputs in
       ``tests/test_student_dashboard_evidence.py``
     - :doc:`User guide <../user-guide/index>` (``docs/user-guide/index.rst``)
     - Automated PASS
   * - Caller-owned modal composition
     - :doc:`Adapter contract <phase-4-adapter-contracts>`;
       ``examples/student_dashboard_adapter.py``
     - Open and closed modal checks with underlay and state preservation in
       ``tests/test_student_dashboard_evidence.py``
     - ``docs/_static/images/student-dashboard-modal.svg``
     - Automated PASS
   * - Resize rebuild and modifier-free presentation
     - ``examples/student_dashboard_adapter.py``;
       fixture revision ``phase4-v2``
     - Injected wide, narrow, tiny, and wide sequence plus portable command text checks in
       ``tests/test_student_dashboard_evidence.py``
     - :doc:`Sphinx integration guide <../integration/index>`
     - Automated PASS
   * - Windows and Linux package-side behavior
     - Dependency-free reference example
     - ``tests/test_examples.py`` on the Windows/Linux Python 3.11--3.13 CI matrix
     - ``examples/student_dashboard_adapter.py`` with ``--no-color``
     - CI PASS
   * - Stable package boundary
     - ``utui.__all__`` and project metadata
     - ``tests/test_public_api_docs.py``;
       ``tests/test_release_metadata.py``
     - :doc:`API reference <../api/index>`
     - Automated PASS

``CI PASS`` means that the synthetic package-side example ran in the supported CI environments.
It does not mean that the real student application has been integrated or manually accepted on
those platforms.

Automated verification
----------------------

Run the library-side evidence from the repository root:

.. code-block:: console

   python -m pytest
   python -m compileall -q src tests examples docs/conf.py
   python -m sphinx -E -W --keep-going -b html docs docs/_build/html
   python examples/student_dashboard_adapter.py --no-color --width 100 --height 24
   python examples/student_dashboard_adapter.py --no-color --width 89 --height 38
   git diff --check

These commands verify synthetic frames and the approved one-way boundary. They do not read
``.student-lab-layout.json`` or exercise consumer dictionaries, and they do not rerun the
separately recorded consumer integration.

Versioned evidence files
------------------------

The matrix is protected by repository-relative paths so moved or missing evidence fails tests:

* ``docs/architecture/phase-4-adapter-contracts.rst`` and
  ``docs/architecture/phase-4-verification.rst``;
* ``docs/integration/index.rst``, ``docs/user-guide/index.rst``,
  ``docs/developer-guide/index.rst``, and ``docs/examples/index.rst``;
* ``docs/_static/images/student-dashboard-wide.svg``,
  ``docs/_static/images/student-dashboard-narrow.svg``, and
  ``docs/_static/images/student-dashboard-modal.svg``;
* ``examples/student_dashboard_adapter.py`` and
  ``examples/student_dashboard_fixtures.py``;
* ``tools/generate_phase4_images.py``;
* ``tests/test_student_dashboard_adapter.py``,
  ``tests/test_student_dashboard_evidence.py``, ``tests/test_examples.py``,
  ``tests/test_public_api_docs.py``, ``tests/test_phase4_contract.py``, and
  ``tests/test_docs_assets.py``.

Consumer evidence
-----------------

The consumer work was completed separately in ``TheBitPoets/2cornot2c``. These records prove the
integration without moving application dictionaries, persistence, commands, output, or redraw
ownership into this library:

.. list-table:: Consumer-owned integration evidence
   :header-rows: 1
   :widths: 29 17 54

   * - Evidence
     - Status
     - Consumer-owned record
   * - Raw application-dictionary projection
     - Automated PASS
     - ``TheBitPoets/2cornot2c#488`` / PR `#489
       <https://github.com/TheBitPoets/2cornot2c/pull/489>`__ / merge
       ``221d93780b30276160820a4b13fc4fc38a744d96``; projection tests cover all ten stable
       identifiers and neutral unavailable values
   * - ``.student-lab-layout.json`` round trips and invalid-file fallback
     - Automated PASS
     - ``TheBitPoets/2cornot2c#488`` / PR #489 and ``TheBitPoets/2cornot2c#492`` / PR `#493
       <https://github.com/TheBitPoets/2cornot2c/pull/493>`__ / merge
       ``852e3a0834f75f88da68f6ee6688878ff1015796``; normalized layout state remains consumer-owned
   * - Existing command mapping and modifier-free alternatives
     - Automated PASS
     - ``TheBitPoets/2cornot2c#492`` / PR `#493
       <https://github.com/TheBitPoets/2cornot2c/pull/493>`__ / merge
       ``852e3a0834f75f88da68f6ee6688878ff1015796``; the CLI retains modifier-free commands and owns
       dispatch
   * - Legacy ASCII renderer rollout and failure fallback
     - Automated PASS
     - ``TheBitPoets/2cornot2c#492`` / PR #493; explicit ``auto|utui|legacy`` selection and
       failure fallback are covered by consumer tests
   * - Windows student-TUI integration
     - Consumer CI PASS
     - ``TheBitPoets/2cornot2c#494`` / PR `#495
       <https://github.com/TheBitPoets/2cornot2c/pull/495>`__ / merge
       ``a626417ec822eaf7cd1f4b2d6ba4058488968534``; no-skip consumer run `30176994325
       <https://github.com/TheBitPoets/2cornot2c/actions/runs/30176994325>`__ passed on Windows with
       Python 3.11--3.13
   * - Linux student-TUI integration
     - Consumer CI PASS
     - ``TheBitPoets/2cornot2c#494`` / PR #495 / merge
       ``a626417ec822eaf7cd1f4b2d6ba4058488968534``; the same no-skip run `30176994325
       <https://github.com/TheBitPoets/2cornot2c/actions/runs/30176994325>`__ passed on Linux with
       Python 3.11--3.13

Consumer documentation closeout is recorded by ``TheBitPoets/2cornot2c#562``, PR `#567
<https://github.com/TheBitPoets/2cornot2c/pull/567>`__, and merge
``0bebc0a895bef564a55ca5256e1ceb98d9f5192e``. The consumer continues to own application
dictionaries, persistence, commands, the event loop, terminal clearing and printing, redraw
timing, and the legacy fallback. ``Consumer CI PASS`` is automated evidence on hosted Windows and
Linux runners; it is not a claim of a new manual real-terminal session.

Release boundary
----------------

The ``0.4.0`` metadata, changelog, migration guide, and consumer evidence are prepared by issue
`#59 <https://github.com/TheBitPoets/utui/issues/59>`_. No tag or GitHub Release is evidence until
all automated gates and package builds pass, CI is green, and two consecutive clean review rounds
refer to the same HEAD. The closeout PR must merge first. Then maintainers verify CI on its exact
``master`` merge commit, create annotated tag ``v0.4.0`` on that commit, publish a matching GitHub
Release using the ``0.4.0`` changelog section, verify the tag and release, close #59, close parent
#25, and finally close milestone ``Integration-ready v0.4``. PyPI publication and attached binary
assets remain outside this release.
