.. program:: qvm-run-vm

==========
qvm-run-vm
==========

NAME
====
:program:`qvm-run-vm` - run a specified command in a specified qube

SYNOPSIS
========

:program:`qvm-run-vm` [OPTIONS] :samp:`vmname` :samp:`command` :samp:`arguments`

Executes a command in another qube using the ``qubes.VMShell`` RPC service.  The
arguments are joined with spaces and passed to :command:`bash -c`.

Standard input, output, and error are connected to the command.  Unlike :doc:`manpages/qvm-run`
in an :term:`admin qube`, this tool does not propagate exit codes, nor does it offer protection
against the remote qube messing with your terminal if standard output is your
terminal.

You can use ``@dispvm`` or ``$dispvm`` instead of `:samp:`vmname` to start a new :term:`disposable`.

OPTIONS
=======
.. option:: --dispvm

    Pass this option instead of vmname to start new disposable

.. option:: --help 

   Show an help text

.. option:: --no-gui 

   Run the command without GUI


AUTHORS
=======
| Joanna Rutkowska <joanna at invisiblethingslab dot com>
| Rafal Wojtczuk <rafal at invisiblethingslab dot com>
| Marek Marczykowski <marmarek at invisiblethingslab dot com>
