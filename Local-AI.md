# Local AI

[`ravenrs-ai`](https://github.com/alexkads/RavenRS/blob/master/crates/ravenrs-ai) runs models on the CPU in plain Rust, so building your app still needs nothing but Cargo, and what people ask never leaves their computer.

- **Offers only what fits.** `ModelManager` checks memory and disk, then downloads with progress and verified hashes. The catalog has LFM3, Gemma 3, Qwen, Llama 3.2, Phi-3 and Mistral, from 0.4 to 5 GB.
- **Takes actions safely.** A model can choose among your app's tools, but your code reads the data and does the work, so it never makes up a number.
- **Speaks.** A local voice model gives assistants a voice and narrates [[Training Films]].

`Chat`, `ModelPicker` and `FloatingPanel` put it on screen. Local models run on the desktop, not in the browser.
