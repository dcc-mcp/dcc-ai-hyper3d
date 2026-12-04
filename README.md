# DCC-AI Hyper3D

Hyper3D's public API as a reusable [DCC-MCP](https://github.com/dcc-mcp)
skill. One host-neutral skill supplies cloud generation, model processing,
texture generation, task queries and local asset delivery to any adapter.

## Capabilities

| Tool | Operation |
| --- | --- |
| `create_rodin_task` | Text/image/multiview generation, Gen 1/1.5, Gen 2 and Gen 2.5, all documented options |
| `create_agentic_task` | Image-driven Agentic Beta, basic/standard/pro, automatic or explicit route |
| `create_polygen_task` | Low-poly generation from Rodin assets, models, images or text |
| `create_bang_task` | Split/process an existing Rodin asset or uploaded model, with topology controls |
| `create_texture_task` | Generate textures from an uploaded model and reference images; local runtime accepts one to five |
| `get_task_status` | Query every sub-job using the returned subscription key |
| `get_download_links` | Obtain fresh temporary result URLs |
| `get_balance` | Read account balance and paginated usage history |
| `download_assets` | Check completion, save selected/all outputs, return hashes and asset descriptors |

This implements the eight public API endpoints listed in the
[API reference](skill/hyper3d/references/API.md), with request coverage verified
on 2026-11-19. Files upload inline with the submission. Newer public endpoints
such as Rigging and Generate Images remain outside this bundle.

**Clean Topology:** the website now offers `Fast` / `Legacy` versions. A
2026-11-06 check found no corresponding public operation with the same name.
The official Low-poly API is available through `create_polygen_task`, while
the website operation remains a separate feature until its public contract is
confirmed. The skill includes
[routing guidance and current limits](skill/hyper3d/references/API.md#clean-topology-website)
for these requests.
Website and native-plugin feature parity requires separate acceptance.

## Install

Requires Python 3.7+, `dcc-mcp-core>=0.20.44`, network access and a Hyper3D
API account. The bundle adds no Python dependency. The CLI examples use the
standalone `dccmcp` CLI. If it is missing, inspect and follow the [official CLI installation
instructions](https://github.com/dcc-mcp/dcc-mcp-cli#install). Older Core
installations may provide only `dcc-mcp-cli`; verify the resolved `dccmcp`
executable and version before using the examples.

Use the standalone `dccmcp` CLI as the standard installation path. Install the
reviewed source revision or the catalog entry with the commands below, then
reload skill discovery in the target adapter.

Set **`HYPER3D_API_KEY`** in the environment of the process running the skill
before starting the adapter. The provider's `RODIN_API_KEY` spelling is also
accepted. Store the credential outside this repository; never pass it as a
tool argument.

The source repository can be installed at an explicitly reviewed commit:

```text
dccmcp marketplace add-repo dcc-mcp/dcc-ai-hyper3d --commit <FULL_40_CHARACTER_COMMIT_SHA> --dcc any
```

The [official catalog entry](https://github.com/dcc-mcp/marketplace/blob/f6d998c43da1654b7ea264f9d903d529fd0a4b35/marketplace.json#L541-L566) was version 0.1.2 as of 2026-12-03,
pinned to an eight-tool source revision without PolyGen. This repository's
default-branch 0.1.4 skill had nine tools at that date; use a reviewed source commit when you
need that newer contract. To request the catalog entry through the shared
catalog, use:

```text
dccmcp marketplace install dcc-ai-hyper3d --dcc all
```

Host-side fallback only: clone this repository and add its absolute `skill`
directory to `DCC_MCP_SKILL_PATHS` for the adapter process when the CLI cannot
run inside the host. Separate multiple paths with the platform's path
separator. Restart or reload skill discovery, search for `hyper3d`, then load
the skill and use the tool slugs it returns. This is not the standard install
path and does not manage skill versions for other DCC hosts.

Shared installation makes the same tools available to Maya, Blender, Houdini,
3ds Max, Unreal and other DCC-MCP adapters. The adapter owns native scene
import and must support the selected output format.

## Use

Submit `create_rodin_task` with, for example:

```json
{
  "parameters": {
    "tier": "Gen-2.5-Medium",
    "prompt": "A wooden treasure chest, game-ready prop",
    "geometry_file_format": "glb",
    "material": "PBR"
  }
}
```

Supported provider options are declared inside `parameters`, preserving their
exact names; consult the tool schema for its current coverage. For example, the
provider documents texture `preview_render`, which this bundle does not expose.
Add `image_paths` for image/multiview input. Model uploads
use `model_path`. Paths are local to the adapter machine. An omitted Rodin tier
uses `Gen-2.5-Medium` explicitly, rather than the provider's legacy default.

Successful submission returns `context.task_uuid` and
`context.subscription_key`; preserve both. Wait at least five seconds, query
`get_task_status`, and back off toward thirty seconds while work is pending.
When every job reports `Done`, call `download_assets` with both identifiers
and an absolute `output_dir`. Inspect `context.files` and
`context.asset_descriptors`, then hand a supported model descriptor to the
target adapter's typed importer. See [workflows and recovery](skill/hyper3d/references/WORKFLOWS.md).

Generation consumes provider credits and has no automatic retries. A transport
timeout can leave submission acceptance unknown. Recheck the provider account
before submitting again. Signed URLs expire and API files have limited
retention; download promptly. Completed local files are never overwritten.

Descriptors follow the core `AssetDescriptor` shape. Provenance records the
provider and task; generated asset license, physical units and orientation are
not supplied by the API and must be verified before import. MIT covers this
integration's code. It does not grant rights to uploaded/generated content.

## Validate

```text
python -m pip install dcc-mcp-core==0.20.44 pyyaml jsonschema
python -m unittest discover -s tests -v
dccmcp lint skill/hyper3d --warnings-as-errors --no-update-maintenance
```

Tests use offline fixtures and do not spend account credits. CI checks Python
3.7 and 3.12 on Windows and Linux. The [2026-10-23 live acceptance](docs/live-acceptance-2026-10-23.md)
covered all four paid submission routes, five downloads, and native imports in
Maya 2027.2 and Blender 5.2.0, at a total experiment cost of 2.5 credits.
See that report for per-format material and unit limits. Agentic remains a
provider beta.

The [2026-10-24 expanded acceptance](docs/live-acceptance-2026-10-24.md)
records 21 completed paid cases for 14.5 credits: nine Rodin tiers, all Agentic
tiers, Bang upload/instruction modes, all six texture modes and all five output
formats across sampled workflows. Together with the earlier Gen-2.5-Low cases,
every documented Rodin tier has a completed example. These 21 paid submissions
used the direct Python runtime harness.

The [character acceptance addendum](docs/live-acceptance-2026-10-24-heroes.md)
adds two completed paid generations through actual MCP HTTP calls, bringing
the expanded round to **23 cases and 15.5 credits**. It separates generated
mesh/UV/PBR, Blender-authored rigs and clips, and Godot runtime checks. Native
near-view and scripted motion samples were approved; controlled OS-input and
Web acceptance remain pending. This is representative
coverage; parameter effects, option combinations, error cases and cross-DCC
imports are not exhaustively validated.

From a source checkout, [the acceptance harness](skill/hyper3d/references/WORKFLOWS.md#local-acceptance-harness)
reads one explicit action from JSON stdin and records private state separately
from a sanitized report. It never retries a paid submission automatically.
