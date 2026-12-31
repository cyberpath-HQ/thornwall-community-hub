# server

Rust workspace member that builds the `thornwall-community-hub` service binary.

## Purpose

Bootstrap placeholder for the self-hostable Apache-2.0 community threat
intelligence hub. The final service will implement the
HTTPS batch submission endpoint, hybrid-signed feed bundles, anti-poisoning
quorum voting, indicator and vote TTL cleanup and the optional admin UI.

## Usage

```bash
cargo run -p thornwall-community-hub -- --help
cargo run -p thornwall-community-hub -- --version
cargo test -p thornwall-community-hub
```

## Dependencies

No external crates at the bootstrap skeleton (offline build). Runtime
dependencies will be centralized in `[workspace.dependencies]` when the service
implementation lands.

## License

Apache-2.0. See the repository root `LICENSE` and `LICENSES/Apache-2.0.txt`.
