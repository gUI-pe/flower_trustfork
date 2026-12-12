# Flower Fleet API contract notes

Inspected the checkout at `main` (`a7fd40c86`, Flower 1.47.0).

## How to interpret the contract

`framework/proto/flwr/proto/fleet.proto` contains Fleet request/response message definitions but **no `service Fleet { ... }` block or literal `rpc` lines** in this checkout. The current Fleet API is protobuf-over-HTTP: its logical RPC names and paths are defined in `framework/py/flwr/supernode/fleet_http_client.py`, and the handlers/routes are in `framework/py/flwr/superlink/routers/fleet/router.py`. There are 12 logical Fleet operations below. The client also retains an `rpc_method` string for each operation.

`repeated T` means a list of `T`; `map<K, V>` means a key/value map; an empty response message has no fields.

## Fleet operations

| RPC | Request fields and types | Response fields and types | Purpose guess |
|---|---|---|---|
| **RegisterNode** - registration | `RegisterNodeFleetRequest`: `public_key: bytes` | `RegisterNodeFleetResponse`: `node_id: uint64` | Create a node record and assign its ID. |
| **ActivateNode** - registration/lifecycle | `ActivateNodeRequest`: `public_key: bytes`, `heartbeat_interval: double` | `ActivateNodeResponse`: `node_id: uint64` | Activate a registered node and establish its heartbeat lease. |
| DeactivateNode - lifecycle | `DeactivateNodeRequest`: `node_id: uint64` | `DeactivateNodeResponse`: *(empty)* | Mark a node inactive. |
| UnregisterNode - lifecycle | `UnregisterNodeFleetRequest`: `node_id: uint64` | `UnregisterNodeFleetResponse`: *(empty)* | Remove or retire a node registration. |
| **SendNodeHeartbeat** - heartbeat | `SendNodeHeartbeatRequest`: `node: Node`, `heartbeat_interval: double` | `SendNodeHeartbeatResponse`: `success: bool` | Refresh node liveness/online status. |
| **PullMessages** - work pull | `PullMessagesRequest`: `node: Node`, `message_ids: repeated string` | `PullMessagesResponse`: `reconnect: Reconnect`, `messages_list: repeated Message`, `message_object_trees: repeated ObjectTree` | Fetch queued work/messages and any associated object references. |
| **PushMessages** - work push | `PushMessagesRequest`: `node: Node`, `messages_list: repeated Message`, `message_object_trees: repeated ObjectTree`, `clientapp_runtime_list: repeated double` | `PushMessagesResponse`: `reconnect: Reconnect`, `results: map<string, uint32>`, `objects_to_push: repeated string`, `session_id: string` | Submit results/replies and indicate any objects the node must upload. |
| GetRun | `GetRunRequest`: `node: Node`, `run_id: uint64` | `GetRunResponse`: `run: Run` | Retrieve run configuration/state needed by a node. |
| GetFab | `GetFabRequest`: `node: Node`, `hash_str: string`, `run_id: uint64` | `GetFabResponse`: `fab: Fab` | Fetch the Flower App Bundle (FAB) associated with a run/hash. |
| PushObject | `PushObjectRequest`: `node: Node`, `run_id: uint64`, `object_id: string`, `object_content: bytes`, `session_id: string` | `PushObjectResponse`: `stored: bool` | Upload an object/blob to the SuperLink. |
| PullObject | `PullObjectRequest`: `node: Node`, `run_id: uint64`, `object_id: string` | `PullObjectResponse`: `object_found: bool`, `object_available: bool`, `object_content: bytes` | Retrieve an object/blob, reporting whether it exists and is available. |
| ConfirmMessageReceived | `ConfirmMessageReceivedRequest`: `node: Node`, `run_id: uint64`, `message_object_id: string` | `ConfirmMessageReceivedResponse`: *(empty)* | Acknowledge receipt of a message object. |

## Referenced message types

- `Node` (`node.proto`): `node_id: uint64`.
- `Reconnect` (`fleet.proto`): `reconnect: uint64`.
- `Message` (`message.proto`): `metadata: Metadata`, `content: RecordDict`, `error: Error`.
- `ObjectTree` (`message.proto`): `object_id: string`, `children: repeated ObjectTree`.
- `Run` (`run.proto`) and `Fab` (`fab.proto`) are response submessages; `Fab` has `hash_str: string`, `content: bytes`, and `verifications: map<string, string>`.

## API sources

- Schema: `framework/proto/flwr/proto/fleet.proto`, `heartbeat.proto`, `message.proto`, `node.proto`, `run.proto`, and `fab.proto`.
- Client method names and HTTP paths: `framework/py/flwr/supernode/fleet_http_client.py`.
- Server routes: `framework/py/flwr/superlink/routers/fleet/router.py`.
