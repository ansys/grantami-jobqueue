.. _ref_release_notes:

Release notes
#############

This document contains the release notes for the project.

.. vale off

.. towncrier release notes start

`1.4.0 <https://github.com/ansys/grantami-jobqueue/releases/tag/v1.4.0>`_ - December 03, 2026
=============================================================================================

.. tab-set::


  .. tab-item:: Added

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Add ExcelValidateJob support
          - `#450 <https://github.com/ansys/grantami-jobqueue/pull/450>`_


  .. tab-item:: Fixed

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Convert class-scoped fixtures to class methods
          - `#415 <https://github.com/ansys/grantami-jobqueue/pull/415>`_

        * - Remove enum-tools dependency
          - `#460 <https://github.com/ansys/grantami-jobqueue/pull/460>`_


  .. tab-item:: Documentation

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Chore: update CHANGELOG for v1.3.0
          - `#363 <https://github.com/ansys/grantami-jobqueue/pull/363>`_


  .. tab-item:: Maintenance

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Add 2026 R1 release server to CI
          - `#336 <https://github.com/ansys/grantami-jobqueue/pull/336>`_

        * - Configure dependabot to use uv
          - `#341 <https://github.com/ansys/grantami-jobqueue/pull/341>`_

        * - Update ansys/actions to v10.2.7
          - `#358 <https://github.com/ansys/grantami-jobqueue/pull/358>`_

        * - Bump version number on main to 1.4.0.dev0
          - `#364 <https://github.com/ansys/grantami-jobqueue/pull/364>`_

        * - Fix server_check.py call in CI
          - `#382 <https://github.com/ansys/grantami-jobqueue/pull/382>`_

        * - Run tests on 2027 R1
          - `#437 <https://github.com/ansys/grantami-jobqueue/pull/437>`_

        * - Update ansys actions to 10.3.6
          - `#438 <https://github.com/ansys/grantami-jobqueue/pull/438>`_

        * - Drop support for python 3.10 and 3.11
          - `#454 <https://github.com/ansys/grantami-jobqueue/pull/454>`_

        * - Update to ServerAPI 27R1 bindings
          - `#456 <https://github.com/ansys/grantami-jobqueue/pull/456>`_

        * - Disable version verification on internal dev build publication
          - `#457 <https://github.com/ansys/grantami-jobqueue/pull/457>`_

        * - Bump serverapi-openapi to 6.0.0rc0
          - `#461 <https://github.com/ansys/grantami-jobqueue/pull/461>`_

        * - Update authors/maintainers to Synopsys, Inc. and ANSYS, Inc.
          - `#462 <https://github.com/ansys/grantami-jobqueue/pull/462>`_

        * - Update LICENSE copyright holder to Synopsys, Inc. and ANSYS, Inc.
          - `#463 <https://github.com/ansys/grantami-jobqueue/pull/463>`_

        * - Conditionally skip integration tests via actions variable
          - `#475 <https://github.com/ansys/grantami-jobqueue/pull/475>`_

        * - Run post-build actions if integration checks are skipped
          - `#476 <https://github.com/ansys/grantami-jobqueue/pull/476>`_

        * - Bump serverapi-openapi to stable 6.0.0
          - `#478 <https://github.com/ansys/grantami-jobqueue/pull/478>`_

        * - Source serverapi-openapi from public PyPI
          - `#480 <https://github.com/ansys/grantami-jobqueue/pull/480>`_

        * - Prepare release 1.4.0rc0
          - `#481 <https://github.com/ansys/grantami-jobqueue/pull/481>`_

        * - Allow Release job to run despite skipped server checks
          - `#484 <https://github.com/ansys/grantami-jobqueue/pull/484>`_

        * - Manually update setup-uv, ansys, and PyPA actions
          - `#496 <https://github.com/ansys/grantami-jobqueue/pull/496>`_

        * - Bump openapi-common to 2.4.2
          - `#522 <https://github.com/ansys/grantami-jobqueue/pull/522>`_

        * - Add 2027 R1 server configuration and remove 2024 R1 server configuration
          - `#523 <https://github.com/ansys/grantami-jobqueue/pull/523>`_

        * - Remove development server from CI on release branch
          - `#526 <https://github.com/ansys/grantami-jobqueue/pull/526>`_

        * - Prepare 1.4.0 release
          - `#527 <https://github.com/ansys/grantami-jobqueue/pull/527>`_


`1.4.0rc0 <https://github.com/ansys/grantami-jobqueue/releases/tag/v1.4.0rc0>`_ - October 07, 2026
==================================================================================================

.. tab-set::


  .. tab-item:: Added

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Add ExcelValidateJob support
          - `#450 <https://github.com/ansys/grantami-jobqueue/pull/450>`_


  .. tab-item:: Fixed

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Convert class-scoped fixtures to class methods
          - `#415 <https://github.com/ansys/grantami-jobqueue/pull/415>`_

        * - Remove enum-tools dependency
          - `#460 <https://github.com/ansys/grantami-jobqueue/pull/460>`_


  .. tab-item:: Documentation

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Chore: update CHANGELOG for v1.3.0
          - `#363 <https://github.com/ansys/grantami-jobqueue/pull/363>`_


  .. tab-item:: Maintenance

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Add 2026 R1 release server to CI
          - `#336 <https://github.com/ansys/grantami-jobqueue/pull/336>`_

        * - Configure dependabot to use uv
          - `#341 <https://github.com/ansys/grantami-jobqueue/pull/341>`_

        * - Update ansys/actions to v10.2.7
          - `#358 <https://github.com/ansys/grantami-jobqueue/pull/358>`_

        * - Bump version number on main to 1.4.0.dev0
          - `#364 <https://github.com/ansys/grantami-jobqueue/pull/364>`_

        * - Fix server_check.py call in CI
          - `#382 <https://github.com/ansys/grantami-jobqueue/pull/382>`_

        * - Run tests on 2027 R1
          - `#437 <https://github.com/ansys/grantami-jobqueue/pull/437>`_

        * - Update ansys actions to 10.3.6
          - `#438 <https://github.com/ansys/grantami-jobqueue/pull/438>`_

        * - Drop support for python 3.10 and 3.11
          - `#454 <https://github.com/ansys/grantami-jobqueue/pull/454>`_

        * - Update to ServerAPI 27R1 bindings
          - `#456 <https://github.com/ansys/grantami-jobqueue/pull/456>`_

        * - Disable version verification on internal dev build publication
          - `#457 <https://github.com/ansys/grantami-jobqueue/pull/457>`_

        * - Bump serverapi-openapi to 6.0.0rc0
          - `#461 <https://github.com/ansys/grantami-jobqueue/pull/461>`_

        * - Update authors/maintainers to Synopsys, Inc. and ANSYS, Inc.
          - `#462 <https://github.com/ansys/grantami-jobqueue/pull/462>`_

        * - Update LICENSE copyright holder to Synopsys, Inc. and ANSYS, Inc.
          - `#463 <https://github.com/ansys/grantami-jobqueue/pull/463>`_

        * - Conditionally skip integration tests via actions variable
          - `#475 <https://github.com/ansys/grantami-jobqueue/pull/475>`_

        * - Run post-build actions if integration checks are skipped
          - `#476 <https://github.com/ansys/grantami-jobqueue/pull/476>`_

        * - Bump serverapi-openapi to stable 6.0.0
          - `#478 <https://github.com/ansys/grantami-jobqueue/pull/478>`_

        * - Source serverapi-openapi from public PyPI
          - `#480 <https://github.com/ansys/grantami-jobqueue/pull/480>`_

        * - Prepare release 1.4.0rc0
          - `#481 <https://github.com/ansys/grantami-jobqueue/pull/481>`_

        * - Allow Release job to run despite skipped server checks
          - `#484 <https://github.com/ansys/grantami-jobqueue/pull/484>`_


`1.3.0 <https://github.com/ansys/grantami-jobqueue/releases/tag/v1.3.0>`_ - March 05, 2026
==========================================================================================

.. tab-set::


  .. tab-item:: Added

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Add examples extra
          - `#313 <https://github.com/ansys/grantami-jobqueue/pull/313>`_


  .. tab-item:: Dependencies

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Update tornado to v6.5
          - `#229 <https://github.com/ansys/grantami-jobqueue/pull/229>`_

        * - Update serverapi-openapi to 5.1.0rc0
          - `#309 <https://github.com/ansys/grantami-jobqueue/pull/309>`_

        * - Update ansys-grantami-serverapi-openapi to 5.1.0
          - `#312 <https://github.com/ansys/grantami-jobqueue/pull/312>`_

        * - Bump pyparsing to 3.3.1
          - `#320 <https://github.com/ansys/grantami-jobqueue/pull/320>`_

        * - Bump nbconvert to v7.17.0
          - `#340 <https://github.com/ansys/grantami-jobqueue/pull/340>`_


  .. tab-item:: Miscellaneous

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Update lock file
          - `#250 <https://github.com/ansys/grantami-jobqueue/pull/250>`_

        * - Add security.md file
          - `#253 <https://github.com/ansys/grantami-jobqueue/pull/253>`_

        * - Prepare 1.3rc0 release
          - `#319 <https://github.com/ansys/grantami-jobqueue/pull/319>`_

        * - Replace dev test server with 2026 R1 release server
          - `#335 <https://github.com/ansys/grantami-jobqueue/pull/335>`_

        * - Revert 1.3.0rc0 changelog
          - `#337 <https://github.com/ansys/grantami-jobqueue/pull/337>`_

        * - Prepare 1.3.0rc1 release
          - `#359 <https://github.com/ansys/grantami-jobqueue/pull/359>`_

        * - Prepare 1.3.0 release
          - `#362 <https://github.com/ansys/grantami-jobqueue/pull/362>`_


  .. tab-item:: Documentation

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Update changelog for v1.2.0
          - `#257 <https://github.com/ansys/grantami-jobqueue/pull/257>`_

        * - Fix changelog fragments
          - `#355 <https://github.com/ansys/grantami-jobqueue/pull/355>`_


  .. tab-item:: Maintenance

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Bump version to 1.3.0.dev0
          - `#223 <https://github.com/ansys/grantami-jobqueue/pull/223>`_

        * - Add 2025 R2 stable test VM
          - `#225 <https://github.com/ansys/grantami-jobqueue/pull/225>`_

        * - Fix version number on main branch
          - `#234 <https://github.com/ansys/grantami-jobqueue/pull/234>`_

        * - Remove migrated changes from changelog.md
          - `#258 <https://github.com/ansys/grantami-jobqueue/pull/258>`_

        * - Update CONTRIBUTORS.md
          - `#262 <https://github.com/ansys/grantami-jobqueue/pull/262>`_

        * - Handle trailing slash on test server URL during test VM warmup
          - `#274 <https://github.com/ansys/grantami-jobqueue/pull/274>`_

        * - Add support for python 3.14
          - `#306 <https://github.com/ansys/grantami-jobqueue/pull/306>`_

        * - Add code vulnerability check
          - `#314 <https://github.com/ansys/grantami-jobqueue/pull/314>`_

        * - Add actions security check
          - `#315 <https://github.com/ansys/grantami-jobqueue/pull/315>`_

        * - Migrate Poetry to UV for Package Management and CI
          - `#327 <https://github.com/ansys/grantami-jobqueue/pull/327>`_

        * - Fix test step name
          - `#332 <https://github.com/ansys/grantami-jobqueue/pull/332>`_

        * - Restore uv packages in frozen mode
          - `#339 <https://github.com/ansys/grantami-jobqueue/pull/339>`_


`1.2.0 <https://github.com/ansys/grantami-jobqueue/releases/tag/v1.2.0>`_ - July 10, 2025
=========================================================================================

.. tab-set::


  .. tab-item:: Fixed

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Fix documentation server for build
          - `#239 <https://github.com/ansys/grantami-jobqueue/pull/239>`_


  .. tab-item:: Dependencies

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Update jinja2 to 3.1.6, cryptography to 44.0.1
          - `#188 <https://github.com/ansys/grantami-jobqueue/pull/188>`_

        * - Update ansys-openapi-common to v2.2.2
          - `#190 <https://github.com/ansys/grantami-jobqueue/pull/190>`_

        * - Bump version to 1.2.0.dev1
          - `#196 <https://github.com/ansys/grantami-jobqueue/pull/196>`_

        * - Tighten serverapi-openapi version specifier
          - `#219 <https://github.com/ansys/grantami-jobqueue/pull/219>`_

        * - Remove private PyPI references
          - `#220 <https://github.com/ansys/grantami-jobqueue/pull/220>`_


  .. tab-item:: Miscellaneous

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Prepare 1.2.0 release
          - `#256 <https://github.com/ansys/grantami-jobqueue/pull/256>`_


  .. tab-item:: Documentation

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Bump serverapi-openapi to 2025 R2 development version
          - `#178 <https://github.com/ansys/grantami-jobqueue/pull/178>`_

        * - Tidy up changelog entries
          - `#207 <https://github.com/ansys/grantami-jobqueue/pull/207>`_

        * - Add additional detail to 'output_file_names' docstring
          - `#208 <https://github.com/ansys/grantami-jobqueue/pull/208>`_

        * - Improve documentation for Granta MI version support
          - `#215 <https://github.com/ansys/grantami-jobqueue/pull/215>`_

        * - Include changelog in documentation
          - `#228 <https://github.com/ansys/grantami-jobqueue/pull/228>`_


  .. tab-item:: Maintenance

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Fix version number on main branch
          - `#168 <https://github.com/ansys/grantami-jobqueue/pull/168>`_

        * - chore: update CHANGELOG for v1.1.0
          - `#169 <https://github.com/ansys/grantami-jobqueue/pull/169>`_

        * - Bump codespell to 2.3.0 and fix issues
          - `#176 <https://github.com/ansys/grantami-jobqueue/pull/176>`_

        * - Support dependabot PRs while in development
          - `#180 <https://github.com/ansys/grantami-jobqueue/pull/180>`_

        * - Shutdown all VMs after CI is complete
          - `#184 <https://github.com/ansys/grantami-jobqueue/pull/184>`_

        * - Allow External Code Execution for Dependabot
          - `#185 <https://github.com/ansys/grantami-jobqueue/pull/185>`_

        * - Run integration tests on previous releases
          - `#186 <https://github.com/ansys/grantami-jobqueue/pull/186>`_

        * - Add Granta MI 2024 R1 integration tests
          - `#189 <https://github.com/ansys/grantami-jobqueue/pull/189>`_

        * - Use PyPI-authored publish action
          - `#210 <https://github.com/ansys/grantami-jobqueue/pull/210>`_

        * - Generate provenance attestations
          - `#211 <https://github.com/ansys/grantami-jobqueue/pull/211>`_

        * - Use git SHA to pin action version
          - `#217 <https://github.com/ansys/grantami-jobqueue/pull/217>`_

        * - Add integration checks completeness check
          - `#224 <https://github.com/ansys/grantami-jobqueue/pull/224>`_

        * - Move release branch to use 25R2 release VM
          - `#226 <https://github.com/ansys/grantami-jobqueue/pull/226>`_

        * - Prepare 1.2.0rc0 release
          - `#233 <https://github.com/ansys/grantami-jobqueue/pull/233>`_


`1.1.0 <https://github.com/ansys/grantami-jobqueue/releases/tag/v1.1.0>`_ - 2024-12-13
======================================================================================

.. tab-set::


  .. tab-item:: Added

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Add support for virtual paths
          - `#147 <https://github.com/ansys/grantami-jobqueue/pull/147>`_


  .. tab-item:: Changed

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Don't generate changelog fragments for dependabot PRs
          - `#90 <https://github.com/ansys/grantami-jobqueue/pull/90>`_

        * - Update version to v1.1
          - `#92 <https://github.com/ansys/grantami-jobqueue/pull/92>`_

        * - chore: update CHANGELOG for v1.0.1
          - `#104 <https://github.com/ansys/grantami-jobqueue/pull/104>`_

        * - Don't create changelog fragments for pre-commit updates
          - `#121 <https://github.com/ansys/grantami-jobqueue/pull/121>`_


  .. tab-item:: Fixed

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Fix 1.0.2 changelog
          - `#144 <https://github.com/ansys/grantami-jobqueue/pull/144>`_


  .. tab-item:: Dependencies

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Bump ServerAPI to 25R1
          - `#132 <https://github.com/ansys/grantami-jobqueue/pull/132>`_

        * - Upgrade serverapi-openapi to 4.0.0rc0
          - `#148 <https://github.com/ansys/grantami-jobqueue/pull/148>`_

        * - Bump grantami-serverapi-openapi to 4.0.0
          - `#149 <https://github.com/ansys/grantami-jobqueue/pull/149>`_


  .. tab-item:: Documentation

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Fix link to Issues on contribution page
          - `#156 <https://github.com/ansys/grantami-jobqueue/pull/156>`_


  .. tab-item:: Maintenance

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Auto-approve pre-commit-ci pull requests
          - `#130 <https://github.com/ansys/grantami-jobqueue/pull/130>`_

        * - Add job to release to private PyPI
          - `#133 <https://github.com/ansys/grantami-jobqueue/pull/133>`_

        * - chore: update CHANGELOG for v1.0.2
          - `#141 <https://github.com/ansys/grantami-jobqueue/pull/141>`_

        * - Add release environment in CI and prevent release without successful changelog step
          - `#143 <https://github.com/ansys/grantami-jobqueue/pull/143>`_

        * - Use Production VM for CI on release branch
          - `#154 <https://github.com/ansys/grantami-jobqueue/pull/154>`_

        * - Prepare for v1.1.0 release
          - `#167 <https://github.com/ansys/grantami-jobqueue/pull/167>`_


`1.0.2 <https://github.com/ansys/grantami-jobqueue/releases/tag/v1.0.2>`_ - 2024-10-03
======================================================================================

.. tab-set::


  .. tab-item:: Changed

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Use Release VM
          - `#105 <https://github.com/ansys/grantami-jobqueue/pull/105>`_


  .. tab-item:: Fixed

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Handle lack of job specific outputs
          - `#139 <https://github.com/ansys/grantami-jobqueue/pull/139>`_

        * - Prepare 1.0.2 release
          - `#140 <https://github.com/ansys/grantami-jobqueue/pull/140>`_


  .. tab-item:: Documentation

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Fix installation example for git dependency
          - `#134 <https://github.com/ansys/grantami-jobqueue/pull/134>`_

        * - Add link to supported authentication schemes
          - `#135 <https://github.com/ansys/grantami-jobqueue/pull/135>`_

        * - Add link to PyGranta version compatibility documentation
          - `#136 <https://github.com/ansys/grantami-jobqueue/pull/136>`_


  .. tab-item:: Maintenance

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Improve VM management in CI
          - `#137 <https://github.com/ansys/grantami-jobqueue/pull/137>`_


`1.0.1 <https://github.com/ansys/grantami-jobqueue/releases/tag/v1.0.1>`_ - 2024-06-10
======================================================================================

.. tab-set::


  .. tab-item:: Added

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Clarify meaning of JobStatus enum and ensure more import failures result in 'Failed' status
          - `#98 <https://github.com/ansys/grantami-jobqueue/pull/98>`_


  .. tab-item:: Changed

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - CI - 64 - Add doc-changelog action
          - `#78 <https://github.com/ansys/grantami-jobqueue/pull/78>`_

        * - Use trusted publisher
          - `#102 <https://github.com/ansys/grantami-jobqueue/pull/102>`_

        * - Cherry pick PR #102
          - `#103 <https://github.com/ansys/grantami-jobqueue/pull/103>`_


  .. tab-item:: Dependencies

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Prepare 1.0.1 release
          - `#101 <https://github.com/ansys/grantami-jobqueue/pull/101>`_


.. vale on