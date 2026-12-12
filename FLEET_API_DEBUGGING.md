# Debugging SuperNode and SuperLink Fleet API communication

This guide follows Fleet API traffic between a local Flower SuperNode and
SuperLink, with emphasis on `PullMessages`, `PullObject`, `PushMessages`, and
`PushObject`. The SuperNode initiates these HTTP requests, but that does not
mean it decides what work to run. The ServerApp/strategy sends work to the
SuperLink, which queues messages addressed to a SuperNode. The SuperNode polls
with `PullMessages`; the SuperLink returns queued work when available, or an
empty response otherwise. Message metadata and object contents travel in
separate requests, so follow both to understand the full exchange.

In short: the ServerApp tells the SuperLink what work to send; the SuperNode
periodically asks the SuperLink whether work is queued for it. It is polling,
not the SuperNode asking the server to assign or create training work. The
ServerApp-to-SuperLink queueing path is handled by the Runtime API in
[`runtime_handlers.py`](framework/py/flwr/superlink/servicer/runtime/runtime_handlers.py#L130-L218),
while the SuperNode-to-SuperLink polling path uses the Fleet API described
below. After receiving a message, the SuperNode runs the associated app and
later pushes its reply through Fleet API requests.

Use a local development setup or another environment you are authorized to
debug. The example below disables TLS only to simplify a loopback-only test;
do not use `--insecure` on a shared or production network. Do not log message
payloads, credentials, signing keys, or certificate private keys.

## 1. Prepare a local debugging environment

1. Open the repository root in VS Code and select the Python environment used
   for the `framework` project. This checkout's framework setup instructions
   are in [framework/AGENTS.md](framework/AGENTS.md).
2. Ensure the Flower package and its CLI entry points are installed in that
   environment. The `flower-superlink` and `flower-supernode` entry points are
   declared in [framework/pyproject.toml](framework/pyproject.toml#L86-L88).
3. Use a local test Flower app that you can submit to the SuperLink. A message
   exchange requires an active run: without one, the SuperNode will poll but
   there may be no inbound work or outbound reply to inspect.
4. In VS Code, open the source files listed below and set breakpoints before
   starting the processes. Set `justMyCode` to `false` in the launch
   configuration so the debugger can step through Flower's installed package
   source.

The examples use the repository's usual `.venv` location. If your environment
is elsewhere, update the executable paths in the configurations. The SuperLink
and SuperNode must use the same local Fleet API address and compatible TLS
settings.

## 2. Start both processes under the debugger

You can add these entries to `.vscode/launch.json`. They use the console-script
wrappers installed by the framework project, which call the same CLI functions
as the normal `flower-superlink` and `flower-supernode` commands.

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Flower: SuperLink (local Fleet API)",
      "type": "debugpy",
      "request": "launch",
      "program": "${workspaceFolder}/framework/.venv/bin/flower-superlink",
      "args": ["--insecure", "--host", "127.0.0.1", "--port", "9092"],
      "cwd": "${workspaceFolder}/framework",
      "console": "integratedTerminal",
      "justMyCode": false
    },
    {
      "name": "Flower: SuperNode (local Fleet API)",
      "type": "debugpy",
      "request": "launch",
      "program": "${workspaceFolder}/framework/.venv/bin/flower-supernode",
      "args": [
        "--insecure",
        "--superlink",
        "127.0.0.1:9092",
        "--node-config",
        "partition-id=0 num-partitions=1"
      ],
      "cwd": "${workspaceFolder}/framework",
      "console": "integratedTerminal",
      "justMyCode": false
    }
  ]
}
```

5. For the pull path, set breakpoints in:
     - framework/py/flwr/supernode/fleet_http_connection
       .py at receive()
     - framework/py/flwr/superlink/servicer/fleet/fleet_
       handlers.py at pull_messages() and pull_object()
 6. For the push path, set breakpoints in:
     - framework/py/flwr/supernode/start_client_internal
       .py at _push_messages()
     - The send() callback in
       framework/py/flwr/supernode/fleet_http_connection
       .py
     - push_messages() and push_object() in
       framework/py/flwr/superlink/servicer/fleet/fleet_
       handlers.py

Start the SuperLink first, then the SuperNode. The example uses an isolated
loopback address and port `9092`; choose another free local port if needed.
The SuperNode's Runtime API is separate from the Fleet connection. With the
default subprocess isolation mode, the SuperNode also starts a SuperExec
process; that process is not the SuperNode-to-SuperLink Fleet HTTP client.

Next, submit a local test run using the normal workflow for your app. Keep the
SuperLink, SuperNode, and app logs visible. If you already have a working
deployment setup, use its existing app and run procedure rather than changing
the transport configuration just for debugging.

## 3. Understand the request path

The HTTP client serializes a protobuf request, sends it to the Fleet API, checks
the HTTP response, then parses the response protobuf. The common transport is
in [`framework/py/flwr/supercore/protobuf/client.py`](framework/py/flwr/supercore/protobuf/client.py#L161-L202).
The mapping from logical Fleet methods to HTTP paths and protobuf types is in
[`framework/py/flwr/supernode/fleet_http_client.py`](framework/py/flwr/supernode/fleet_http_client.py#L107-L169).

### Pull: SuperLink to SuperNode

1. The SuperNode worker loop calls `receive()` from
   [`start_client_internal.py`](framework/py/flwr/supernode/start_client_internal.py#L235-L277).
2. The callback in
   [`fleet_http_connection.py`](framework/py/flwr/supernode/fleet_http_connection.py#L143-L154)
   sends `PullMessages`. The response contains a message and its `ObjectTree`,
   or no message if no work is available.
3. On the SuperLink, `POST /v1/fleet/pull-messages` is routed by
   [`router.py`](framework/py/flwr/superlink/routers/fleet/router.py#L132-L141)
   to `pull_messages()` in
   [`fleet_handlers.py`](framework/py/flwr/superlink/servicer/fleet/fleet_handlers.py#L191-L244).
4. The SuperNode processes the message in
   [`_pull_and_store_message()`](framework/py/flwr/supernode/start_client_internal.py#L282-L455).
   For an unknown run, this can include `GetRun` and `GetFab`. The message's
   object tree is preregistered, then the referenced object contents are pulled
   separately.
5. `pull_objects()` in
   [`inflatable_utils.py`](framework/py/flwr/supercore/inflatable/inflatable_utils.py#L201-L280)
   invokes the callback in
   [`fleet_http_connection.py`](framework/py/flwr/supernode/fleet_http_connection.py#L187-L194).
   That callback builds a `PullObject` protobuf request using helpers in
   [`inflatable_protobuf_utils.py`](framework/py/flwr/supercore/inflatable/inflatable_protobuf_utils.py#L37-L71).
6. On the SuperLink, `POST /v1/fleet/pull-object` is routed to the handler in
   [`fleet_handlers.py`](framework/py/flwr/superlink/servicer/fleet/fleet_handlers.py#L386-L423).
   The response distinguishes an unknown object from a registered object that
   is not available yet. `pull_objects()` retries the latter with backoff.
7. After the receive attempt, the SuperNode confirms receipt through a separate
   `ConfirmMessageReceived` request. The client callback is in
   [`fleet_http_connection.py`](framework/py/flwr/supernode/fleet_http_connection.py#L208-L217),
   and the matching SuperLink route and handler are in
   [`router.py`](framework/py/flwr/superlink/routers/fleet/router.py#L188-L201)
   and [`fleet_handlers.py`](framework/py/flwr/superlink/servicer/fleet/fleet_handlers.py#L425-L453).

### Push: SuperNode to SuperLink

1. After an app produces an outbound message, the worker loop calls
   [`_push_messages()`](framework/py/flwr/supernode/start_client_internal.py#L457-L565).
   It obtains the message's `ObjectTree` and sends the message metadata first.
2. The `send()` callback in
   [`fleet_http_connection.py`](framework/py/flwr/supernode/fleet_http_connection.py#L156-L185)
   sends `PushMessages`. If the message contains inline content, the callback
   removes it because content objects are transferred separately.
3. The SuperLink route is
   [`router.py`](framework/py/flwr/superlink/routers/fleet/router.py#L143-L151).
   `push_messages()` in
   [`fleet_handlers.py`](framework/py/flwr/superlink/servicer/fleet/fleet_handlers.py#L246-L276)
   stores the message/tree and returns the requested object IDs and a session
   ID.
4. The SuperNode pushes only the requested object IDs. The iterator in
   `_push_messages()` reads those objects from the local object store, then
   `push_object_contents_from_iterable()` in
   [`inflatable_utils.py`](framework/py/flwr/supercore/inflatable/inflatable_utils.py#L155-L199)
   sends them concurrently.
5. The callback in
   [`fleet_http_connection.py`](framework/py/flwr/supernode/fleet_http_connection.py#L196-L206)
   builds `PushObject` requests using the helper in
   [`inflatable_protobuf_utils.py`](framework/py/flwr/supercore/inflatable/inflatable_protobuf_utils.py#L73-L112).
   The request includes the run ID, object ID, session ID, and content bytes.
6. The SuperLink route is
   [`router.py`](framework/py/flwr/superlink/routers/fleet/router.py#L170-L178),
   and the handler storing the object is
   [`fleet_handlers.py`](framework/py/flwr/superlink/servicer/fleet/fleet_handlers.py#L350-L383).

## 4. Recommended breakpoint order

For one end-to-end pull, set breakpoints in this order:

1. `receive()` in `fleet_http_connection.py`.
2. `PullMessages` in `fleet_http_client.py` or `_unary_unary()` in
   `protobuf/client.py`.
3. The SuperLink `pull_messages()` route/handler.
4. `_pull_and_store_message()` in `start_client_internal.py`.
5. `pull_objects()` and the SuperNode `pull_object()` callback.
6. The SuperLink `pull_object()` handler.
7. `confirm_message_received()` on both client and server sides.

For one end-to-end push, set breakpoints in this order:

1. `_push_messages()` in `start_client_internal.py`.
2. The SuperNode `send()` callback and the `PushMessages` HTTP call.
3. The SuperLink `push_messages()` route/handler. Inspect its returned object
   IDs and session ID.
4. `push_object_contents_from_iterable()` and the SuperNode `push_object()`
   callback. This path uses a thread pool, so expect object pushes to run on
   worker threads and possibly reach breakpoints in a different order.
5. The SuperLink `push_object()` route/handler.

At each stop, compare the run ID, message ID, object ID, object-tree IDs,
requested object IDs, and session ID. Prefer metadata and byte lengths over
printing serialized request bodies or object contents.

## 5. Alternative: debug the focused tests

If you do not yet have a local app that produces a message exchange, use the
focused tests to inspect the client callbacks, object helpers, and SuperLink
handlers. Run these from the `framework` directory with the project's Python
environment:

```sh
python -m pytest py/flwr/supernode/fleet_http_connection_test.py
python -m pytest py/flwr/supernode/start_client_internal_test.py
python -m pytest py/flwr/supercore/inflatable/inflatable_protobuf_utils_test.py
python -m pytest py/flwr/superlink/servicer/fleet/fleet_handlers_test.py
```

In VS Code, use **Debug Test** on the relevant pytest test, or configure the
Python test debugger and set `justMyCode` to `false`. The tests cover narrower
pieces of the flow; an app run is still useful for observing the complete
SuperNode/SuperLink exchange.

## 6. Troubleshooting observations

- **No `PullMessages` request:** Check that the SuperNode connected to the
  expected address, completed node registration/activation, and entered the
  worker loop. With no pending work, it polls and receives an empty response.
- **A message arrives but no object bytes do:** Compare the IDs in the message
  tree with the `PullObject` calls. Check the SuperLink response's
  `object_found` and `object_available` fields; an unavailable object may be
  retried with backoff.
- **No outbound `PushMessages`:** A response is pushed only after the app has
  produced an outbound message and its task has completed. Check the task and
  message state in `_push_messages()` before assuming the HTTP client is at
  fault.
- **`PushMessages` succeeds but no `PushObject` follows:** Inspect the
  `objects_to_push` response. If it is empty, the SuperLink did not request
  object contents for that message.
- **A request reaches the client but not the handler:** Stop in
  `_unary_unary()` and inspect the HTTP status, URL path, and exception. Then
  check the corresponding route registration and authentication middleware.
- **Breakpoints do not bind:** Confirm VS Code selected the framework
  interpreter, the entry-point path is from that environment, the package
  points at this checkout, and `justMyCode` is `false`.

## 7. Before designing a trust-manager change

Use the observed call boundaries to design an explicit, authorized extension
point, such as a configured client adapter or middleware with a defined
destination and policy. Preserve the existing TLS certificate validation,
node authentication, retry behavior, message acknowledgements, and object
session semantics. Avoid transparent traffic interception or changing the
SuperLink destination without an explicit configuration decision. Add tests
around both the client callback behavior and the matching SuperLink handler
before changing the protocol path.
