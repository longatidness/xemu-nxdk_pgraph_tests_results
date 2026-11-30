# Same-machine xemu baseline for nxdk_pgraph_tests

Results of [nxdk_pgraph_tests](https://github.com/abaire/nxdk_pgraph_tests) from **unmodified xemu master
7632d78ea8** (0.8.139-27), run on the same PC, GPU, driver and runner settings as the results in
[longatidness/xemu-dev_pgraph_test_results](https://github.com/longatidness/xemu-dev_pgraph_test_results).

That repository's CI compares a branch's results with the best-matching baseline in a repository of this name.
abaire's [xemu-nxdk_pgraph_tests_results](https://github.com/abaire/xemu-nxdk_pgraph_tests_results) has no
RTX 2060 SUPER results, so the comparison there fell back to xemu 0.8.134 on an AMD RX 9070, mixing GPU and
version differences with the change under test. This baseline isolates the change.

Layout follows abaire's: `main` holds only the metadata of each run (used to pick a baseline); the branch
`archive/<version folder>` holds the images.

- Machine: AMD Ryzen 7 5800X3D, NVIDIA GeForce RTX 2060 SUPER, driver 617.42, Windows 10 22H2.
- OpenGL and Vulkan runs. The Windows runner labels both `gl_`; the Vulkan folder was renamed to `vk_` and given
  `renderer.json` `{"vulkan": true}` by hand.
- Master itself is not fully repeatable on this machine: W_buffering, Vertex_shader_rounding_tests, Stencil,
  Surface_pitch, Texture_signed_component_tests and Antialiasing_tests vary between two master runs.
