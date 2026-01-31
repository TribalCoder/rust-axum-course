# Rust Axum Course

## Rust Axum Production Coding

https://youtu.be/3cA_mk4vdWY?si=ie_jBaYcfLIsWhP1

## First course

https://youtu.be/XZtlD_m59sM?si=cA0R-ppMnTq8STM1

Bookmark: completed!

## Dev (REPL)

```sh
# Terminal 1 - To run the server.
cargo watch -q -c -w src/ -x run

# Terminal 2 - To run the tests.
cargo watch -q -c -w tests/ -x "test -q quick_dev -- --nocapture"
```