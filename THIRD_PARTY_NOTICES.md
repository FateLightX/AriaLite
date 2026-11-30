# Third-Party Notices

## aria2-next 3.1.3

AriaLite bundles prebuilt `aria2-next` executables as separate local download-engine components:

- `Sources/AriaLite/Resources/motrix-next-engine-aarch64-apple-darwin`
- `Sources/AriaLite/Resources/motrix-next-engine-x86_64-apple-darwin`

Upstream project: <https://github.com/AnInsomniacy/aria2-next><br>
Upstream release: <https://github.com/AnInsomniacy/aria2-next/releases/tag/v3.1.3><br>
Corresponding source: <https://github.com/AnInsomniacy/aria2-next/archive/refs/tags/v3.1.3.tar.gz>

The sidecars are licensed under GNU General Public License version 2. The complete GPL-2.0 text is included at [third_party/aria2-next/COPYING](third_party/aria2-next/COPYING). AriaLite's Swift source is independently licensed under the MIT License; it communicates with the engine over JSON-RPC and does not link against the engine.

### Bundled Asset Record

| Architecture | Upstream release asset | SHA-256 |
| --- | --- | --- |
| Apple Silicon | `aria2-next-3.1.3-macos-arm64` | `ec3530cd2f5a6cd4c150b1dcd9c07e54a79f6327723136203e7ca954fdab7b21` |
| Intel | `aria2-next-3.1.3-macos-x86_64` | `37e418b1059574d0dfbcc16b12fb2f03de4bc28b6ff4f6f58b904e0708e6a55c` |

Distributors must preserve the GPL notice and make the corresponding upstream source available with the sidecar distribution.
