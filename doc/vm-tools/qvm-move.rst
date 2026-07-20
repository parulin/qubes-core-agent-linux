.. program:: qvm-move

===========
qvm-move(1)
===========

NAME
====
qvm-move - move specified files to a destination VM. Prompt user to select a destination VM. 

.. warning:: Does not work in dom0. See: :doc:`qvm-move-to-vm`

SYNOPSIS
========

:program:`qvm-move` [--without-progress] [--ignore-symlinks] :samp:`FILE` :samp:`[FILE ...]`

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
