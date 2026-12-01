# ajson mirror

[ajson](https://github.com/sbcgua/ajson), renamed to the `zabaputil_` namespace
of [abap-util](https://github.com/abap-util/abap-util), with the local patches
of `.github/scripts/patch.mjs` applied after every run.

`npm run mirror` regenerates `src/` from upstream; the `build` workflow does it
every week and merges the result. Consumers take `src/` from here:

* abap-util vendors it into `src/00/01` as it is
* abap2UI5 vendors the objects it needs into `src/00/01` and renames them to its
  own namespace (`zabaputil_cl_ajson` becomes `z2ui5_cl_ui5_ajson`) - see its
  `.github/workflows/vendor-mirror.yaml`

## License

ajson is the work of Alexander Tsybulsky and its contributors, published under
the MIT License - [LICENSE](LICENSE) is upstream's file, with its copyright
notice. The renaming and the patches of this mirror are under the same licence.
A project that takes `src/` from here carries that notice along.
