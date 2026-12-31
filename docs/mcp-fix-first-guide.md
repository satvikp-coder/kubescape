# "What Should I Fix First?" with Kubescape and an MCP Client

> **Draft for `kubescape/kubescape#6452` (target site: `kubescape/kubescape.io`).** Every tool name, argument, default, and `unknown` reason below is verified directly against `cmd/mcpserver/what_to_fix_first.go` and [`docs/mcp-server.md`](mcp-server.md). Per `#6452`'s acceptance criteria, **run every command on a real `kind` cluster and capture real output before submitting upstream.**

## 1. Prerequisites

- A Kubernetes cluster (for example, `kind`) with the Kubescape operator installed with **vulnerability scanning** and **relevancy / runtime profiling** enabled.
- The `kubescape` CLI installed locally.
- An MCP-compatible client (for example, VS Code, Claude Desktop, or `gemini-cli`).

## 2. Start `kubescape mcpserver`

See [`mcp-server.md`](mcp-server.md) for transport options (stdio / SSE) and full client configuration snippets. In stdio mode, configure your MCP client to invoke:

```json
{
  "mcpServers": {
    "kubescape": {
      "command": "kubescape",
      "args": ["mcpserver"]
    }
  }
}
```

## 3. Ask "What Should I Fix First?"

The `what_to_fix_first` MCP tool (`cmd/mcpserver/what_to_fix_first.go`) is **read-only** and **never starts a scan**. It ranks workloads using stored vulnerability manifests across five signals:

1. **severity**
2. **loaded** (whether the vulnerable package is loaded at runtime, from the filtered report)
3. **exposure** (`external`, `open`, `unknown`, or `isolated`)
4. **blast radius** (what the workload's ServiceAccount can do)
5. **fixable** (whether a fixed version exists)

### Verified Tool Parameters

| Parameter | Type | Default / Range | Notes |
| :--- | :--- | :--- | :--- |
| `namespace` | string | omitted (cluster-wide) | Restrict ranking to one namespace. |
| `min_severity` | string | `High` | `Critical`, `High`, `Medium`, `Low`, or `Negligible`. |
| `exposure` | string | omitted | Comma-separated: `external`, `open`, `unknown`, `isolated`. |
| `loaded_only` | bool | `false` | Keeps `unknown` findings because `unknown` is not proof a package is unused. |
| `fixable_only` | bool | `false` | Only count findings with a fixed version. |
| `limit` | number | `10` (`1` to `50`) | Max workloads returned. |
| `top_findings` | number | `3` (`0` to `20`) | Findings listed per workload; counts always cover every finding. |

Example prompt:
> *"Using `what_to_fix_first` with `min_severity: High` and `fixable_only: true`, what should I fix first and why?"*

*(Live `kind` cluster example output intentionally omitted here — capture real output on a cluster before opening the PR to `kubescape.io`.)*

## 4. Why Is a Signal `unknown`?

In `what_to_fix_first`, an `unknown` signal receives **middle points** and explains why (it is a prioritization aid, not proof of exploitability). From `cmd/mcpserver/what_to_fix_first.go:40-44`:

- **Relevancy is off:** the workload's report is not filtered (`kubescape.io/context: filtered`), so Kubescape does not know which packages are loaded.
- **Image-only report:** only the image's full report exists (relevancy is off, or the container's runtime profile is not ready yet).
- **Profiling not completed:** the report lacks `kubescape.io/profile-status: completed`, so a package not seen loaded yet may still load later.
- **Scanner/DB version mismatch:** the filtered and full reports were generated with different scanner or vulnerability database versions.
- **PURL mismatch or missing PURL:** the filtered and full reports list different PURLs for the package (or at least one is missing), so they cannot be matched confidently.
- **Missing RBAC:** insufficient permissions to read `Services`, `Roles`, or `ClusterRoles` prevents determining `exposure` or `blast radius`.
