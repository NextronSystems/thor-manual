.. Index:: THOR Thunderstorm

THOR Thunderstorm Service
=========================

THOR Thunderstorm exposes THOR's scanning capabilities as a RESTful web
service. It receives submitted samples and returns scan results.

Thunderstorm Deployment
^^^^^^^^^^^^^^^^^^^^^^^

The THOR package contains a separate binary under
``tools/thunderstorm``. When started, this binary listens on a selected
network interface and port while running THOR in the background. When
samples are received, it forwards them to THOR for scanning and returns
the results.

.. figure:: ../images/image7.png
   :alt: THOR Thunderstorm Overview

   THOR Thunderstorm Overview

The following table lists all Thunderstorm command-line flags:

.. csv-table::
  :file: ../csv/thunderstorm.csv
  :widths: 30, 25, 45
  :delim: ;
  :header-rows: 1

THOR flags can be passed after the Thunderstorm flags using
``./tools/thunderstorm <thunderstorm-flags> -- <thor-flags>`` or set via
a THOR template (see :ref:`core/templates:scan templates`). This can be
used, for example, to:

* forward logs with ``--remote-log``
* specify a custom log location
* disable selected features

Service License Type
^^^^^^^^^^^^^^^^^^^^

To run THOR in Thunderstorm service mode, you need a special license
type named ``Service License`` that allows this mode of operation.

For limited evaluation periods, we may also allow other license types to
run THOR in service mode so customers can test the service and its
integration into other solutions.

Thunderstorm Collectors
^^^^^^^^^^^^^^^^^^^^^^^

We provide several collectors, both as binaries and as scripts, in
`our GitHub repository <https://github.com/NextronSystems/thunderstorm-collector/>`_.
These collectors can be used to automatically transmit all files, or a
selected subset of files, from an endpoint to a Thunderstorm instance.

Thunderstorm API Client
^^^^^^^^^^^^^^^^^^^^^^^

We provide a free and open-source command-line client written in Python
to communicate with the Thunderstorm service:

`thunderstormAPI on GitHub <https://github.com/NextronSystems/thunderstormAPI>`_

It can be installed with:

.. code-block:: console

   nextron@unix:~$ pip install thunderstormAPI

Thunderstorm API Documentation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The API documentation is integrated into the web service.

Simply visit the service URL, e.g.: :samp:`http://my-server:8080/`

.. figure:: ../images/image8.png
   :alt: Thunderstorm API documentation

   Thunderstorm API documentation

Server Installer Script for Linux
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The GitHub repository
`nextron-helper-scripts <https://github.com/NextronSystems/nextron-helper-scripts>`_
contains a script that installs Thunderstorm as a systemd service on
Linux:

`thunderstorm-installer.sh <https://github.com/NextronSystems/nextron-helper-scripts/blob/master/thunderstorm/thunderstorm-installer.sh>`_

To install a THOR Thunderstorm server, do these steps:

#. Put a THOR Service license file in the current working directory.
#. Download the installer script:

   .. code-block:: console

      nextron@unix:~$ wget https://raw.githubusercontent.com/NextronSystems/nextron-helper-scripts/master/thunderstorm/thunderstorm-installer.sh
      nextron@unix:~$ chmod +x thunderstorm-installer.sh

#. Start the installer script:

   .. code-block:: console

      nextron@unix:~$ sudo ./thunderstorm-installer.sh

.. warning::
   Scripts from the internet can cause damage to your system. Examine
   the script before you start it.

The installer script installs THOR 11 in ``/opt/nextron/thunderstorm``
and adds the service ``thor-thunderstorm``. The service starts the
``tools/thunderstorm`` binary. By default, Thunderstorm listens on port
8080 on all network interfaces. Use the parameter ``uninstall`` to
remove all components after a proof of concept.

.. list-table::
   :header-rows: 1
   :widths: 40, 60

   * - Component
     - Path
   * - Configuration (Thunderstorm and THOR flags)
     - ``/etc/thunderstorm/thunderstorm.conf``
   * - THOR, signatures, and license
     - ``/opt/nextron/thunderstorm``
   * - Uploaded samples and queue
     - ``/var/lib/thunderstorm``
   * - Scan results
     - ``/var/log/thunderstorm``
   * - Service log
     - ``journalctl -u thor-thunderstorm``

For THOR 10.7, use the scripts in the ``thor10`` folder of the
repository.

For more information, refer to the
`THOR Thunderstorm Setup Guide <https://thor-thunderstorm-setup-guide.nextron-systems.com/en/latest/>`_.

Thunderstorm Update
^^^^^^^^^^^^^^^^^^^

Thunderstorm updates the signatures automatically at intervals of 24
hours (refer to ``--signature-update-interval``). Thunderstorm then
restarts THOR to load the new signatures. The Thunderstorm service stays
available during this restart. Samples that it receives in this time
wait in its queue until THOR scans them (refer to
:ref:`deployment/thunderstorm:synchronous and asynchronous modes`).

Thunderstorm uses ``thor-util`` for the update. ``thor-util`` uses the
license in the THOR directory. The Thunderstorm user must have write
access to the THOR directory.

To update the signatures manually, enter:

.. code-block:: console

   nextron@unix:~$ thor-util update

To upgrade THOR and the signatures, stop the service. Then enter:

.. code-block:: console

   nextron@unix:~$ thor-util upgrade

For more information about these functions, refer to the
`THOR Util Manual <https://thor-util-manual.nextron-systems.com/en/latest/>`_.

Thunderstorm Update Script
""""""""""""""""""""""""""

The Linux installer script installs the update script
``thunderstorm-update`` in ``/usr/local/sbin``.

To update the signatures and reload the service, enter:

.. code-block:: console

   nextron@unix:~$ sudo thunderstorm-update

To stop the service, upgrade THOR and the signatures, and start the
service again, enter:

.. code-block:: console

   nextron@unix:~$ sudo thunderstorm-update full

Source Identification
^^^^^^^^^^^^^^^^^^^^^

The log file generated by THOR Thunderstorm does not include the current
host as the hostname in each line. By default, it uses the sender's IP
address. Thunderstorm does not resolve this address to a name.

However, each source can set a ``source`` value in the request and
override the automatically determined hostname. This allows users to use
custom values collected or set on the sending endpoint.

.. code-block:: console

   nextron@unix:~$ curl -X POST "http://myserver:8080/api/check?source=test" -F "file=@sample.exe"

Synchronous and Asynchronous Modes
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Thunderstorm supports two submission modes: synchronous and
asynchronous.

Synchronous submission is the default. In this mode, the sender waits
for the scan result. The result is empty if no detection occurs, or
contains matching elements if a threat is identified.

In asynchronous mode, the sender does not wait for the scan result.
Instead, it always receives a receipt with an ID, which can either be
discarded or used to query the service later. This mode is best suited
for use cases where the sender does not need immediate scan results and
batch submission speed is the priority.

.. list-table::
   :header-rows: 1
   :widths: 30, 30, 40

   * - Aspect
     - Synchronous
     - Asynchronous
   * - Server API Endpoint
     - /api/check
     - /api/checkAsync
   * - ThunderstormAPI Client Parameter
     -
     - --asyn
   * - Advantage
     - Returns scan result
     - Faster submission
   * - Disadvantage
     - Client waits for the result of each sample
     - No immediate scan result on the client side

In both modes, the Thunderstorm service keeps submitted samples in an
on-disk queue and scans them as resources become available. In
synchronous mode, the request waits until THOR has scanned the sample.
In asynchronous mode, the request returns immediately. The
number of queued files can be queried through the status endpoint
``/api/status`` and viewed on the status page (``http://<host>:8080/``).

SSL/TLS
^^^^^^^

We generally do not recommend SSL/TLS because it can reduce submission
performance. However, if you transfer files through networks with
IDS/IPS appliances, using an SSL/TLS-protected tunnel can help prevent
IDS alerts and IPS-triggered connection resets.

Depending on average sample size, submission frequency, and the number
of different sources, transmission can take up to twice as much time.

The thunderstormAPI client does not verify the server certificate by
default. In this use case, the main goal of SSL/TLS is often to
transport potentially malicious samples through monitored network
segments without triggering IDS/IPS controls. You can enable
certificate verification with the ``--verify`` command-line flag or the
corresponding ``verify`` parameter in the API library.
