These are set in `.cargo/config.toml`.

| Profile         | Use it for                                                                                                                                                      | Command                                    |
|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------|
| `dev` (default) | Everyday work. No optimisation, full debug info, fast to compile, and hot reload is on.                                                                         | `cargo run -p rs-server`                   |
| `dev-opt`       | Running a real world locally. `dev` with `opt-level = 2`.                                                                                                       | `cargo run --profile dev-opt -p rs-server` |
| `release`       | Production and benchmarks. `opt-level = 3`, fat LTO, and `panic = "unwind"`, which the engine's crash recovery (`catch_unwind`) depends on. Slowest to compile. | `cargo run --release -p rs-server`         |