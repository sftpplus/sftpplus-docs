Python API Event Handler
========================



Introduction
------------

SFTPPlus allows developers to write custom event handlers using the Python programming language.

The handlers are executed in separate independent processes / CPU cores, **without shared memory**.
This is why the `handle()` method of the extension needs to be a `@staticmethod` and always receives the configuration.

The handler is initialized multiple time.
One instance is created in the main process and extra instances are created for each CPU.

A single extension instance can have the `onStart(parent)` / `onStop()`
method called multiple times during its lifetime.
`onStart(parent)` and `onStop()` methods are only called for the instance running in the main process.

Most custom extension are created to only handle a few event IDs.
You can set the list of event IDs that can be handled by your extension via the `TARGET_EVENTS` instance member.
The `TARGET_EVENTS` is accessed after `onStart(parent)`.

The code for the event handler needs to be placed in a Python file (module)
inside the `extension/` folder from the SFTPPlus installation folder.

You can find an extensive example inside the `extension/demo_event_handler.py`
folder of the default SFTPPlus installation.

Below is an example extension code that is also used to document the
available API and functionalities.

..  literalinclude:: ../../extension/demo_event_handler.py
    :language: python
    :linenos:

This event handler can be configured as::

    [event-handlers/56df1d0a-78c6-11e9-a2ff-137be4dbb9a8]
    enabled = yes
    type = extension
    name = python-extension

    entry_point = python:extensions.demo_event_handler.DemoEventHandler

    configuration = some-free-text-configuration


Execution queue
---------------

SFTPPlus will only handle in parallel N events, where N is based on
the number of CPUs available to the OS.

All the other events required to be handled by the extensions are placed
into a queue.

The extension is called to handle the event only when there are free CPUs.

To prevent misconfiguration, there is a hard limit of 10 minutes for how long
an event can stay in the queue and for processing the event.


Vault items access
------------------

Extensions can load PEM certificates that are stored as `trusted-certificates` vault items.

The `parent.getVaultItemContent(vault_item_uuid)` is used to retrieve the concatenated PEM content of the certificates.

The method will validate that the vault item has content.

It will also return expired certificates.


Event data members
------------------

Event values are captured when the event is generated.
Changes to an account or component after that point do not change the event's public values.
The event and its nested dictionaries and lists passed to `getConfiguration(event)` in the main process are read-only.
The `handle(event, configuration)` method receives its own mutable copy, decoded from JSON in the worker process.

Create working copies of the fields that your extension needs to modify.
For example, to add a value to the event data for your own processing::

    data = dict(event.data)
    data['custom_value'] = 'example'

This is a shallow copy.
Copy any nested dictionary or list before modifying it as well.
Changing a working copy does not change the original event or the values seen by another event handler.
Changes to the event in `handle()` also stay within that worker invocation.
Credential access through `event.account.token` remains available in `getConfiguration()`.

The event object received in the handler has the following structure.

.. include:: /developer/event-object.include.rst


OAuth proxy value for extensions
--------------------------------

For OAuth2 based authentication methods, use ``event.account.token['proxy']``
to check whether API calls from extensions should use a proxy.

This value is the resolved ``proxy_value`` (authentication method proxy with
fallback to the global server proxy).

The ``event.account.token['configuration']['proxy']`` member only stores the
raw authentication method ``proxy`` option and can be empty when the proxy is
inherited from the global server configuration.


Reporting partial results with a failure
----------------------------------------

A `RuntimeError` raised without the `events` and `error` arguments is treated as the root cause of the failure.
No additional extension events are emitted in that case.

The worker's `handle()` method can raise `RuntimeError(events, error)`
to emit completed results while reporting a failure.
Initialize it with exactly two positional arguments **in this order**:

1. `events`: a list of event dictionaries, using the same format as the normal return value of `handle()`.
2. `error`: the underlying exception to propagate through the event handler's normal error handling.

For example::

    raise RuntimeError(
        [{'event_id': '20201', 'message': 'Completed the first operation with success.'}],
        ValueError('Failed to complete the remaining operation.'),
    )

SFTPPlus emits the supplied events in order, then converts `error` to its internal exception type
using the error message.
Other exceptions raised by `handle()` are converted in the same way.

Normal error handling emits event `20174`, records the handler's last error
when no more specific error is already set, and counts the handling failure
against the handler's failure limit.

..  note::

    Both arguments must be serializable by Python's pickle protocol because they cross a process boundary.
