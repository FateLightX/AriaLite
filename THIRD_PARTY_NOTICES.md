# Third-Party Notices

## aria2-next 3.1.4

AriaLite bundles prebuilt `aria2-next` executables as separate local download-engine components:

- `Sources/AriaLite/Resources/motrix-next-engine-aarch64-apple-darwin`
- `Sources/AriaLite/Resources/motrix-next-engine-x86_64-apple-darwin`

Upstream project: <https://github.com/AnInsomniacy/aria2-next><br>
Upstream release: <https://github.com/AnInsomniacy/aria2-next/releases/tag/v3.1.4><br>
Corresponding source: <https://github.com/AnInsomniacy/aria2-next/archive/refs/tags/v3.1.4.tar.gz>

The sidecars are licensed under GNU General Public License version 2. The complete GPL-2.0 text is included at [third_party/aria2-next/COPYING](third_party/aria2-next/COPYING). AriaLite's Swift source is independently licensed under the MIT License; it communicates with the engine over JSON-RPC and does not link against the engine.

### Bundled Asset Record

| Architecture | Upstream release asset | SHA-256 |
| --- | --- | --- |
| Apple Silicon | `aria2-next-3.1.4-macos-arm64` | `d51fd5b603f72c2e57873e52f4966cd84d706ae58c4b68034945d245a7fb87ac` |
| Intel | `aria2-next-3.1.4-macos-x86_64` | `7214ba497e2245c7765f6dccf01761bd502db08cf0513c6f875aeaa72e1fcc8b` |

Distributors must preserve the GPL notice and make the corresponding upstream source available with the sidecar distribution.
