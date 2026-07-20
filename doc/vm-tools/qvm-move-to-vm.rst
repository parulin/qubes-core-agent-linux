.. program:: qvm-move-to-vm

=================
qvm-move-to-vm(1)
=================
For use in scripting; for interactive use, use qvm-move.

NAME
====
qvm-move-to-vm - move specified files to specified destination VM. 

.. warning:: Deprecated outside of dom0. See :doc:`qvm-move`

SYNOPSIS
========

:program:`qvm-move-to-vm` [:option:`--without-progress`] [:option:`--ignore-symlinks`] destination_qube_name :samp:`FILE` :samp:`[FILE ...]`

Move :samp:`FILE` to :file:`~/QubesIncoming/{[THIS QUBE'S NAME]}/` in the destination qube.

You will be prompted to select the destination qube. If :samp:`FILE` is a directory, it will be copied recursively.

OPTIONS
=======

If there is a conflict, later options override earlier options.

.. option:: --no-ignore-symlinks 

   Do not ignore symbolic links (default).

.. option:: --ignore-symlinks 

   Ignore symbolic links.

.. option:: --with-progress 

   Show a progress indicator (default).

.. option:: --without-progress 

   Do not show a progress indicator.

.. option:: -h, --help

   Show this message and exit.



AUTHORS
=======
| Joanna Rutkowska <joanna at invisiblethingslab dot com>
| Rafal Wojtczuk <rafal at invisiblethingslab dot com>
| Marek Marczykowski <marmarek at invisiblethingslab dot com>
