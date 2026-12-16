Contrapunctus
=============

This project is an experiment to generate music via AI techniques.
We start with Contrapunct because it has many rules and promises to get
us some results quickly.

The following are notes (mostly in german)

Also interesting are the wikipedia articles on Counterpoint:
https://en.wikipedia.org/wiki/Counterpoint
The german version is not as good for our purposes because it doesn't
contain all the rules:
https://de.wikipedia.org/wiki/Kontrapunkt

Some more articles on musical theory:
https://de.wikipedia.org/wiki/Kirchentonart
https://de.wikipedia.org/wiki/Quintenzirkel

Testing
-------

For testing we're using pytest. You can run the tests with::

    python3 -m pytest test

Coverage
++++++++

The test coverage can be computed with::

    python3 -m pytest -cov contrapunctus test

or more verbose (including a report about untested lines) with::

    python3 -m pytest --cov-report term-missing --cov contrapunctus test

By default this skips long-running tests. You can enable these tests
with the --longrun option::

    python3 -m pytest --cov-report term-missing --cov \
        contrapunctus test --longrun

When running things with MPI it is a good idea to run the ``coverage``
program explicitly (it may be named differently on your installation, on
Debian Linux it is called ``python3-coverage``) and tell it via
``setup.cfg`` to produce separate coverage reports for each CPU::

    mpirun --machinefile ~/.mpi-openmpi-bee+cat --np 8 \
        coverage run --rcfile setup.cfg -m pytest --longrun
    coverage combine --keep
    coverage report -m --include "contrapunctus/*"

Regeln für Cantus Firmus
------------------------

- Sanglich eher stufenweise nicht zu viele Sprünge
  Intervalle: 3, 4, 5, 8 (6)
  Terz, Quart erlaubt, Quint, Octave selten, Sext sehr selten
  Quart gilt als Dissonanz, im Cantus Firmus erlaubt, bei zweiter Stimme
  nicht
- Aufbau Spannung, Höhepunkt, Entspannung
  Fängt an und endet mit Grundton
- Keine Anklänge an Dur und Moll:
  Einfacher: Keine zwei Sprünge hintereinander
- Nach Sprung Schritt in Gegenrichtung

- Anfang und Ende immer Grundton
- Vorletzter Ton zweite Stufe (einen Ton über Grundton)

Grundton: Finalis
Leitton: 7. Stufe einen Halbton unter Grundton

AI Usage
--------

Most of the code originated at a time when coding agents were not yet
available. This includes the circle of fifth implementation (in
circle.py), the gregorian modes in gregorian.py and other framework
things in rhythm.py, tune.py, and gentune.py.

Recently we have coded some checks (in checks.py) with AI support. Often
this included a short prompt to code a new check together with scans
(not OCRd text) from german music theory books. In all cases output from
the coding agent was carefully reviewed line-by-line and in all cases
regression tests were written by hand that verified that the new
implementation performed as it was intended.

As the coding agent harness we used aider_ and later pi_ with Claude
Sonnet from 3.5 to 4.8., later also Claude Opus 4.8. The coding
conventions in CONVENTIONS.rst stem from the time with aider_, they were
generated with aider_ from existing code and then adapted by hand.

.. _aider: https://aider.chat
.. _pi: https://pi.dev

The following checks were implemented with AI support, see the
docstrings of the respective methods for more information (e.g. a
reference to the book that specified the check):

- Base class Harmony_Exception with manual adaptations
- Check_Harmony_Akzentparallelen
- Check_Harmony_Passing_Tone
- Check_Harmony_Nachschlagende_Parallelen
- Check_Melody_Consecutive_Jumps
- Check_Melody_Daniel_Jump
- Check_Melody_laMotte_Jump (only a change to the code, original was
  implemented by hand)
- Exception_Harmony_Passing_Tone
- Exception_Harmony_Wechselnote
- Exception_Harmony_Cambiata
- Exception_Harmony_Suspension
