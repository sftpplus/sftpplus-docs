..  _fault-tolerant-transfers:

Fault-tolerant transfers
========================

SFTPPlus can retry failed file transfers and use temporary destination names
to prevent incomplete files from appearing under their final names.
For recovery from source directory listing or connection failures, see
:ref:`fault-tolerant-source-monitoring`.

..  contents:: :local:


Retrying failed file transfers
------------------------------

The `retry_count` configuration option sets the number of retries for a failed file transfer.
The `retry_wait` option sets the delay in seconds before each retry.
Set `retry_count = 0` to disable these retries.
In both batch and non-batch transfers, each failed file is retried individually.

Once all retries are exhausted, SFTPPlus marks the file transfer as failed and continues processing other files.
Failed files that remain eligible for transfer can be processed again by restarting the transfer.

See the :doc:`transfers configuration reference </transfer/transfers>` for these options.


Batch transfer failures
^^^^^^^^^^^^^^^^^^^^^^^^

For both time-based and marker-based batches,
a file failure does not stop processing the remaining files in the batch.
If any file fails, the batch is reported as failed after all its files have been processed.
Files transferred successfully remain at the destination;
retrying another file does not resend them.
The configured transfer remains active and can process later batches.

Configured after-failure commands run for the failed batch,
while after-success commands are skipped.
See :doc:`external commands </transfer/external-commands>` for configuring these commands.


..  _recovering-failed-locations:

Recovering failed locations
---------------------------

A location that fails after exhausting its retries requires operator intervention.
This recovery procedure applies to all location types.
Review the activity log, correct the error condition, and manually start the location.
Restoring the remote server alone does not restart a failed location.

Transfers using the failed location remain enabled but cannot use it until it recovers.
Transfers with a failed source report `Source has failed`;
those with a failed destination report `Destination has failed`.
When the location starts and connects successfully, affected active transfers resume automatically.
Transfers that were manually stopped or suspended remain stopped or suspended.


..  _transferring-files-with-a-temporary-name:

Transferring files with a temporary name
----------------------------------------

A transfer can send file content using a temporary destination name,
then rename the file to its final destination name after all content has been received.
If the transfer fails before completion,
any partial file left at the destination keeps its temporary name.
This prevents applications from mistaking an incomplete file for the completed file.

Use the `destination_temporary_suffix` configuration option to add a suffix during the transfer.
In the example below, the file `E:\\Reports\\INV-2019-08-23.pdf` is sent to the remote server as `/inbox/INV-2019-08-23.pdf.tmp`.
After the server receives the file, it is renamed to `/inbox/INV-2019-08-23.pdf`::

    [transfers/15d46e5a-25f6-11e9-87b3-0b5ae5eda581]
    source_path = E:\Reports\
    destination_path = /inbox

    destination_temporary_suffix = .tmp

The `.tmp` example above applies when no matching `destination_path_actions` action overrides the suffix.
The `destination_temporary_suffix` option supplies the default temporary suffix;
a matching `temporary-suffix` action replaces it with the action's configured suffix.

To use temporary names for selected files or to use a temporary prefix,
leave `destination_temporary_suffix` empty and configure `destination_path_actions`
with the `temporary-suffix` or `temporary-prefix` action.
See the :ref:`temporary-suffix <configuration-temporary-suffix>` action documentation.
