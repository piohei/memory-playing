For testing working noir version is used.

```sh
noirup -v nightly-2025-04-30 
```

Compile the Noir circuit:

```sh
cd ProveKit/noir-examples/noir-passport-examples/complete_age_check/
nargo compile
```

Generate the Noir Proof Scheme:

```sh
cargo run --release --bin noir-r1cs-profiled prepare ./target/complete_age_check.json -o ./noir-proof-scheme.nps
```

Generate the Noir Proof using the input Toml with profiling for tracy enabled:

```sh
cargo build --release --bin noir-r1cs-profiled && dsymutil ../../../target/release/noir-r1cs-profiled
RUST_BACKTRACE=1 ./../../../target/release/noir-r1cs-profiled prove ./noir-proof-scheme.nps ./Prover.toml -o ./noir-proof.np
```
