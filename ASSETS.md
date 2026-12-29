# The assets of the releases

This file lists each asset of each release of `readaat/voices`. A release holds its packs and its manifest `models.json`.

- The URL of an asset is `https://github.com/readaat/voices/releases/download/<tag>/<asset>`.
- The name of an asset is `<pack id>.<version>.<file>`. The app saves the file under the name `<file>`, in the folder of its pack.
- Each release holds its own copy of each file. So no release points into another release.
- GitHub accepts only an asset under 2 GiB, 2,147,483,648 bytes. The largest asset has 299,033,600 bytes.
- `shasum -a 256 <asset>` gives the SHA-256 of a downloaded asset.

## The sums

| Release | Packs | Assets | Bytes      |
| ------- | ----- | ------ | ---------- |
| `v1`    | 4     | 41     | 1139340809 |
| `v2`    | 15    | 111    | 1916805624 |
| `v3`    | 15    | 111    | 1916804634 |

## The release `v1`

The release `v1` holds version 3 of 4 packs. It also holds the manifest `models.json`. It has 41 assets with 1,139,340,809 bytes in all. The file `models.json` of this repository holds its manifest.

| Pack                       | Version | Assets | Bytes      |
| -------------------------- | ------- | ------ | ---------- |
| `kokoro-en-us-coreml`      | 3       | 11     | 187486252  |
| `kokoro-en-us-int8`        | 3       | 11     | 194411515  |
| `vieneu-vi-fp16`           | 3       | 9      | 396430873  |
| `vieneu-vi-int8`           | 3       | 9      | 361002265  |
| The manifest `models.json` | -       | 1      | 9904       |
| All                        | -       | 41     | 1139340809 |

The column Platforms gives the entries of the manifest that list the asset.

| Asset                                           | Pack                  | Platforms       | Bytes     | SHA-256                                                            |
| ----------------------------------------------- | --------------------- | --------------- | --------- | ------------------------------------------------------------------ |
| `kokoro-en-us-coreml.3.duration_predictor.pte`  | `kokoro-en-us-coreml` | iOS             | 32501419  | `c6ff4b7436bb0a804e7d03fc1486fe7881b7409f811278ba512e9bd1df7342f4` |
| `kokoro-en-us-coreml.3.synthesizer.pte`         | `kokoro-en-us-coreml` | iOS             | 139259326 | `27f842cd7a41c35f174bdfe44152cdb5543c94d9f398879964df1d204186f21b` |
| `kokoro-en-us-coreml.3.lexicon.json`            | `kokoro-en-us-coreml` | iOS             | 6254348   | `b29e9c13190cf211979e8d9c38258cc1cb8e701e5ca1102a0c1f00acd4f55f8e` |
| `kokoro-en-us-coreml.3.phonemizer_en_us.pte`    | `kokoro-en-us-coreml` | iOS             | 7128528   | `3b066bc3188d2541b8f991005bfef0936e3b4fc2d27755bf788712e35dc951d1` |
| `kokoro-en-us-coreml.3.af_heart.bin`            | `kokoro-en-us-coreml` | iOS             | 522240    | `d583ccff3cdca2f7fae535cb998ac07e9fcb90f09737b9a41fa2734ec44a8f0b` |
| `kokoro-en-us-coreml.3.af_bella.bin`            | `kokoro-en-us-coreml` | iOS             | 522240    | `f69d836209b78eb8c66e75e3cda491e26ea838a3674257e9d4e5703cbaf55c8b` |
| `kokoro-en-us-coreml.3.am_michael.bin`          | `kokoro-en-us-coreml` | iOS             | 522240    | `1d1f21dd8da39c30705cd4c75d039d265e9bc4a2a93ed09bc9e1b1225eb95ba1` |
| `kokoro-en-us-coreml.3.LICENSE`                 | `kokoro-en-us-coreml` | iOS             | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-en-us-coreml.3.LICENSE-Phonemis`        | `kokoro-en-us-coreml` | iOS             | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-en-us-coreml.3.NOTICE`                  | `kokoro-en-us-coreml` | iOS             | 1717      | `b6626db64f63f8fd8abfb2090f90a2c34d9f3f9537f4d0bf018f657a07f8ef64` |
| `kokoro-en-us-coreml.3.tags.json`               | `kokoro-en-us-coreml` | iOS             | 761772    | `2cb4225dee01a3be4b6ccf30a1a653312906ae6a78c4b3fc2d470f1453885c3a` |
| `kokoro-en-us-int8.3.duration_predictor.pte`    | `kokoro-en-us-int8`   | Android         | 55731144  | `56af92db085e6ba8353515e7cfd9dd1259d3f8bd9a5285f05f555e338804bd35` |
| `kokoro-en-us-int8.3.synthesizer.pte`           | `kokoro-en-us-int8`   | Android         | 122954864 | `371434294d39a45de9ef54104c3f41b2e5411c074018abc713f96b2ca6d32155` |
| `kokoro-en-us-int8.3.lexicon.json`              | `kokoro-en-us-int8`   | Android         | 6254348   | `b29e9c13190cf211979e8d9c38258cc1cb8e701e5ca1102a0c1f00acd4f55f8e` |
| `kokoro-en-us-int8.3.phonemizer_en_us.pte`      | `kokoro-en-us-int8`   | Android         | 7128528   | `3b066bc3188d2541b8f991005bfef0936e3b4fc2d27755bf788712e35dc951d1` |
| `kokoro-en-us-int8.3.af_heart.bin`              | `kokoro-en-us-int8`   | Android         | 522240    | `d583ccff3cdca2f7fae535cb998ac07e9fcb90f09737b9a41fa2734ec44a8f0b` |
| `kokoro-en-us-int8.3.af_bella.bin`              | `kokoro-en-us-int8`   | Android         | 522240    | `f69d836209b78eb8c66e75e3cda491e26ea838a3674257e9d4e5703cbaf55c8b` |
| `kokoro-en-us-int8.3.am_michael.bin`            | `kokoro-en-us-int8`   | Android         | 522240    | `1d1f21dd8da39c30705cd4c75d039d265e9bc4a2a93ed09bc9e1b1225eb95ba1` |
| `kokoro-en-us-int8.3.LICENSE`                   | `kokoro-en-us-int8`   | Android         | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-en-us-int8.3.LICENSE-Phonemis`          | `kokoro-en-us-int8`   | Android         | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-en-us-int8.3.NOTICE`                    | `kokoro-en-us-int8`   | Android         | 1717      | `b6626db64f63f8fd8abfb2090f90a2c34d9f3f9537f4d0bf018f657a07f8ef64` |
| `kokoro-en-us-int8.3.tags.json`                 | `kokoro-en-us-int8`   | Android         | 761772    | `2cb4225dee01a3be4b6ccf30a1a653312906ae6a78c4b3fc2d470f1453885c3a` |
| `vieneu-vi-fp16.3.vieneu_lm.pte`                | `vieneu-vi-fp16`      | iOS and Android | 299033600 | `98bc6c0ff5fbe75a2d0b963499a369cddb8a64780a93272ee477b5f04e92cb21` |
| `vieneu-vi-fp16.3.moss_decoder_coreml_fp16.pte` | `vieneu-vi-fp16`      | iOS             | 23457078  | `b81980a6518346a46d33ae6a8f7c87d990d4e9db87fc91944c68f3b8bc313dc8` |
| `vieneu-vi-fp16.3.moss_decoder_cpu_fp16.pte`    | `vieneu-vi-fp16`      | Android         | 23656704  | `e1b28e6291c52d8cda2bc54cbe346634891d820603b62ed9cb04906d7faa3cd9` |
| `vieneu-vi-fp16.3.vieneu_config.json`           | `vieneu-vi-fp16`      | iOS and Android | 759       | `d4b59b999d91141598bd2d2538af6b78aa447b82b3835b9205cd8d01b3626571` |
| `vieneu-vi-fp16.3.vieneu_voices.json`           | `vieneu-vi-fp16`      | iOS and Android | 172088    | `f1e662fc3f42c8dc1e7b22665a138098e799cff0a185ba98e5179ee64a8beab0` |
| `vieneu-vi-fp16.3.vieneu_tokenizer.json`        | `vieneu-vi-fp16`      | iOS and Android | 8071      | `50e46581664097dd722d5871137d40bbc26bbc9d99813b42b5d4789f53e0c01d` |
| `vieneu-vi-fp16.3.sea_g2p.bin`                  | `vieneu-vi-fp16`      | iOS and Android | 50090973  | `707c1d8952c41ac6e1d89d2d246a4cf4de8cf7649d74aecb1493c52a5168a498` |
| `vieneu-vi-fp16.3.LICENSE`                      | `vieneu-vi-fp16`      | iOS and Android | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `vieneu-vi-fp16.3.NOTICE`                       | `vieneu-vi-fp16`      | iOS and Android | 243       | `7dbb4a1844dc6642444ac2e0e809897cdd12e6ef280dfc12364459dbbf9dd721` |
| `vieneu-vi-int8.3.vieneu_lm.pte`                | `vieneu-vi-int8`      | iOS and Android | 263604992 | `d71130beae12572e512d4840c1032eda674f9ef937987adf0eadc6bef2d4bf3a` |
| `vieneu-vi-int8.3.moss_decoder_coreml_fp16.pte` | `vieneu-vi-int8`      | iOS             | 23457078  | `b81980a6518346a46d33ae6a8f7c87d990d4e9db87fc91944c68f3b8bc313dc8` |
| `vieneu-vi-int8.3.moss_decoder_cpu_fp16.pte`    | `vieneu-vi-int8`      | Android         | 23656704  | `e1b28e6291c52d8cda2bc54cbe346634891d820603b62ed9cb04906d7faa3cd9` |
| `vieneu-vi-int8.3.vieneu_config.json`           | `vieneu-vi-int8`      | iOS and Android | 759       | `d4b59b999d91141598bd2d2538af6b78aa447b82b3835b9205cd8d01b3626571` |
| `vieneu-vi-int8.3.vieneu_voices.json`           | `vieneu-vi-int8`      | iOS and Android | 172088    | `f1e662fc3f42c8dc1e7b22665a138098e799cff0a185ba98e5179ee64a8beab0` |
| `vieneu-vi-int8.3.vieneu_tokenizer.json`        | `vieneu-vi-int8`      | iOS and Android | 8071      | `50e46581664097dd722d5871137d40bbc26bbc9d99813b42b5d4789f53e0c01d` |
| `vieneu-vi-int8.3.sea_g2p.bin`                  | `vieneu-vi-int8`      | iOS and Android | 50090973  | `707c1d8952c41ac6e1d89d2d246a4cf4de8cf7649d74aecb1493c52a5168a498` |
| `vieneu-vi-int8.3.LICENSE`                      | `vieneu-vi-int8`      | iOS and Android | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `vieneu-vi-int8.3.NOTICE`                       | `vieneu-vi-int8`      | iOS and Android | 243       | `7dbb4a1844dc6642444ac2e0e809897cdd12e6ef280dfc12364459dbbf9dd721` |
| `models.json`                                   | -                     | iOS and Android | 9904      | `33899f84ba0d30efae222e489e7499d39881a0a0b5a469612c0c0e937599d171` |

## The release `v2`

The release `v2` holds version 1 of 13 Kokoro packs and version 3 of 2 VieNeu packs. It also holds the manifest `models.json`. It has 111 assets with 1,916,805,624 bytes in all. The file `v2/models.json` of this repository holds its manifest.

| Pack                       | Version | Assets | Bytes      |
| -------------------------- | ------- | ------ | ---------- |
| `kokoro-en-us`             | 1       | 9      | 15726084   |
| `kokoro-en-gb`             | 1       | 8      | 15613769   |
| `kokoro-es`                | 1       | 7      | 8186342    |
| `kokoro-fr`                | 1       | 6      | 7664730    |
| `kokoro-it`                | 1       | 7      | 8186651    |
| `kokoro-pt-br`             | 1       | 6      | 8186189    |
| `kokoro-zh`                | 1       | 13     | 13772826   |
| `kokoro-de-coreml`         | 1       | 7      | 179416479  |
| `kokoro-de-int8`           | 1       | 7      | 186350185  |
| `kokoro-pl-coreml`         | 1       | 7      | 179416512  |
| `kokoro-pl-int8`           | 1       | 7      | 186350218  |
| `kokoro-model-coreml`      | 1       | 4      | 171772544  |
| `kokoro-model-int8`        | 1       | 4      | 178697807  |
| `vieneu-vi-fp16`           | 3       | 9      | 396430873  |
| `vieneu-vi-int8`           | 3       | 9      | 361002265  |
| The manifest `models.json` | -       | 1      | 32150      |
| All                        | -       | 111    | 1916805624 |

The column Platforms gives the entries of the manifest that list the asset.

| Asset                                           | Pack                  | Platforms       | Bytes     | SHA-256                                                            |
| ----------------------------------------------- | --------------------- | --------------- | --------- | ------------------------------------------------------------------ |
| `kokoro-en-us.1.lexicon.json`                   | `kokoro-en-us`        | iOS and Android | 6254348   | `b29e9c13190cf211979e8d9c38258cc1cb8e701e5ca1102a0c1f00acd4f55f8e` |
| `kokoro-en-us.1.phonemizer_en_us.pte`           | `kokoro-en-us`        | iOS and Android | 7128528   | `3b066bc3188d2541b8f991005bfef0936e3b4fc2d27755bf788712e35dc951d1` |
| `kokoro-en-us.1.tags.json`                      | `kokoro-en-us`        | iOS and Android | 761772    | `2cb4225dee01a3be4b6ccf30a1a653312906ae6a78c4b3fc2d470f1453885c3a` |
| `kokoro-en-us.1.af_heart.bin`                   | `kokoro-en-us`        | iOS and Android | 522240    | `d583ccff3cdca2f7fae535cb998ac07e9fcb90f09737b9a41fa2734ec44a8f0b` |
| `kokoro-en-us.1.af_bella.bin`                   | `kokoro-en-us`        | iOS and Android | 522240    | `f69d836209b78eb8c66e75e3cda491e26ea838a3674257e9d4e5703cbaf55c8b` |
| `kokoro-en-us.1.am_michael.bin`                 | `kokoro-en-us`        | iOS and Android | 522240    | `1d1f21dd8da39c30705cd4c75d039d265e9bc4a2a93ed09bc9e1b1225eb95ba1` |
| `kokoro-en-us.1.LICENSE`                        | `kokoro-en-us`        | iOS and Android | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-en-us.1.LICENSE-Phonemis`               | `kokoro-en-us`        | iOS and Android | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-en-us.1.NOTICE`                         | `kokoro-en-us`        | iOS and Android | 2294      | `7d513a8c2b10880026b9efcb3c462d978fe3d8b29dbf4b68d71302617b67b012` |
| `kokoro-en-gb.1.lexicon.json`                   | `kokoro-en-gb`        | iOS and Android | 6664571   | `f4ad98b7725c681be79df533288e20df71db40a89d0cfdead2192f0d61449399` |
| `kokoro-en-gb.1.phonemizer_en_gb.pte`           | `kokoro-en-gb`        | iOS and Android | 7128528   | `6dc0439d20429194234d2acd4b171328e6dc35d5bfe036c023492878591e468b` |
| `kokoro-en-gb.1.tags.json`                      | `kokoro-en-gb`        | iOS and Android | 761772    | `2cb4225dee01a3be4b6ccf30a1a653312906ae6a78c4b3fc2d470f1453885c3a` |
| `kokoro-en-gb.1.bf_emma.bin`                    | `kokoro-en-gb`        | iOS and Android | 522240    | `669fe0647f9dd04fcab92f1439a40eeb4c8b4ab1f82e4996fe3d918ce4a63b73` |
| `kokoro-en-gb.1.bm_daniel.bin`                  | `kokoro-en-gb`        | iOS and Android | 522240    | `6b3194bbceffb746733cbc22c8f593dd44e401a71d53895a2dca891bc595a1e8` |
| `kokoro-en-gb.1.LICENSE`                        | `kokoro-en-gb`        | iOS and Android | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-en-gb.1.LICENSE-Phonemis`               | `kokoro-en-gb`        | iOS and Android | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-en-gb.1.NOTICE`                         | `kokoro-en-gb`        | iOS and Android | 1996      | `bfaf6fb192f8f138b824bbe8cf45de70a2c269d353e4e800582158abf3402792` |
| `kokoro-es.1.lexicon.json`                      | `kokoro-es`           | iOS and Android | 15        | `15fec40a82ec5d74b9311084a12644f0386754ca2ebab9cd14de07e10d9a2071` |
| `kokoro-es.1.phonemizer_es.pte`                 | `kokoro-es`           | iOS and Android | 7128528   | `6aca4ef0c98eba7807f5667b07e7ffcaa6d347917b99d4a37875365cc61cf67d` |
| `kokoro-es.1.ef_dora.bin`                       | `kokoro-es`           | iOS and Android | 522240    | `f66ec66bd295acb18372e37008533a9a3228483ccd294e7538d5d9294ac9a532` |
| `kokoro-es.1.em_alex.bin`                       | `kokoro-es`           | iOS and Android | 522240    | `27809e9eafdcbcfff90a3016c697568676531de2a2c39cee29c96c7bd6b83e95` |
| `kokoro-es.1.LICENSE`                           | `kokoro-es`           | iOS and Android | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-es.1.LICENSE-Phonemis`                  | `kokoro-es`           | iOS and Android | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-es.1.NOTICE`                            | `kokoro-es`           | iOS and Android | 897       | `e10f3e00ada2f2c221954c176d8fac65291b5619e8465ebaa3c7a06c49738bb2` |
| `kokoro-fr.1.lexicon.json`                      | `kokoro-fr`           | iOS and Android | 678       | `45046e48c30815bcba450a46b3179fa26ff840cb1daf624f6d390435a93fb5c9` |
| `kokoro-fr.1.phonemizer_fr.pte`                 | `kokoro-fr`           | iOS and Android | 7128528   | `c0ff65b3d4fba8c73e90bf9a9120f5348f6911c2120cf59f4d5f4b389b240e63` |
| `kokoro-fr.1.ff_siwis.bin`                      | `kokoro-fr`           | iOS and Android | 522240    | `a35f5675ad08948e326ae75fd0ea16ba5d0042e4f76b5f3d1df77d0a48c54861` |
| `kokoro-fr.1.LICENSE`                           | `kokoro-fr`           | iOS and Android | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-fr.1.LICENSE-Phonemis`                  | `kokoro-fr`           | iOS and Android | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-fr.1.NOTICE`                            | `kokoro-fr`           | iOS and Android | 862       | `e8dde5692c3bb67d65d6208eff3649de97cd4c9730054c925d81b208b9f26c07` |
| `kokoro-it.1.lexicon.json`                      | `kokoro-it`           | iOS and Android | 340       | `7739411d35d2fe0158dae8db3fd8155fd89d1d0d0174796e038c2753a9606a5c` |
| `kokoro-it.1.phonemizer_it.pte`                 | `kokoro-it`           | iOS and Android | 7128528   | `f75baa6c9bae2a12fd7028f9445ea1582a6db216e1b7bda0383853f9021f22d8` |
| `kokoro-it.1.if_sara.bin`                       | `kokoro-it`           | iOS and Android | 522240    | `409b69248798fcdc2542330c76953d230710f19b057e59cb82fdc3c4cf71265c` |
| `kokoro-it.1.im_nicola.bin`                     | `kokoro-it`           | iOS and Android | 522240    | `bc578e510d52a96d6940d46f12e96d7b3df00905dbea075113226d100e6e1ab0` |
| `kokoro-it.1.LICENSE`                           | `kokoro-it`           | iOS and Android | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-it.1.LICENSE-Phonemis`                  | `kokoro-it`           | iOS and Android | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-it.1.NOTICE`                            | `kokoro-it`           | iOS and Android | 881       | `d4db1a4cf2d3ee01a5176391c0c4062a2442fc93559ed6f3ba41532e5c5317a2` |
| `kokoro-pt-br.1.phonemizer_pt.pte`              | `kokoro-pt-br`        | iOS and Android | 7128528   | `1034add2800a49af39c9d1daa563fd0b1ec5b19c2174bec6b6159ffac0b43b9d` |
| `kokoro-pt-br.1.pf_dora.bin`                    | `kokoro-pt-br`        | iOS and Android | 522240    | `3da7b5b2d91847ebf5646f57631af6ececae3c29a89cd300f06edf9aa6cfe9ee` |
| `kokoro-pt-br.1.pm_santa.bin`                   | `kokoro-pt-br`        | iOS and Android | 522240    | `8b012db3185778afe2e45a62cbad69db73021774fe68dda634bcc748a982eede` |
| `kokoro-pt-br.1.LICENSE`                        | `kokoro-pt-br`        | iOS and Android | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-pt-br.1.LICENSE-Phonemis`               | `kokoro-pt-br`        | iOS and Android | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-pt-br.1.NOTICE`                         | `kokoro-pt-br`        | iOS and Android | 759       | `88cb8566cc9d9fcb52312a47524f79f87a96e547a188d5c95aa9d5eeffd9efae` |
| `kokoro-zh.1.lexicon.json`                      | `kokoro-zh`           | iOS and Android | 2334963   | `f43304c9c2426545f8491c89ba235bab9e5bd740fdd42c4eeaca6df216f20735` |
| `kokoro-zh.1.segmenter.json`                    | `kokoro-zh`           | iOS and Android | 8288194   | `4079bc04a9028e7fb0e7b015a327b5c65301feb3069d4ba391ff823fa357c200` |
| `kokoro-zh.1.zf_xiaobei.bin`                    | `kokoro-zh`           | iOS and Android | 522240    | `5dde6e1c9c4f12c8b327bc29c0cee361a23b52b952c04636858ba637ec66e640` |
| `kokoro-zh.1.zf_xiaoyi.bin`                     | `kokoro-zh`           | iOS and Android | 522240    | `bc1555c5c486099196ac254bae5e0bb543c121952a3092f50b7d8724f1bc36b3` |
| `kokoro-zh.1.zm_yunjian.bin`                    | `kokoro-zh`           | iOS and Android | 522240    | `de48a00bdbf3649f07162269a2b6e0513604389bfac8a2e6c75cb34b323ad6fa` |
| `kokoro-zh.1.zm_yunxi.bin`                      | `kokoro-zh`           | iOS and Android | 522240    | `7243892fb4e560d47014090ddf010f8b8b790f3c6b029ff82b2ac06aa4e27c8b` |
| `kokoro-zh.1.zm_yunxia.bin`                     | `kokoro-zh`           | iOS and Android | 522240    | `6b2b8fc15b3df19a368daebe5c581c7fabf433ee5b8a17ffd6b3d723cff8936d` |
| `kokoro-zh.1.zm_yunyang.bin`                    | `kokoro-zh`           | iOS and Android | 522240    | `261e2c89470534dbbcb8fd98b8fdc495ec94063d9bb6c8277f7be43cccba3f42` |
| `kokoro-zh.1.LICENSE`                           | `kokoro-zh`           | iOS and Android | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-zh.1.LICENSE-Phonemis`                  | `kokoro-zh`           | iOS and Android | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-zh.1.LICENSE-jieba`                     | `kokoro-zh`           | iOS and Android | 1075      | `18ba0984839f85853b29fadaf992f7dba8fd0ca0fbeae34de2b8735222dc7a37` |
| `kokoro-zh.1.LICENSE-pypinyin`                  | `kokoro-zh`           | iOS and Android | 1105      | `1e6c90014b4912815c296ee64bb6f6280af47e6d4c5d80e86232dfc5defe764c` |
| `kokoro-zh.1.NOTICE`                            | `kokoro-zh`           | iOS and Android | 1627      | `dede050a69fa119220d860a38355fd6297b14b5fcd9fa77d99d2b41c43e65991` |
| `kokoro-de-coreml.1.duration_predictor.pte`     | `kokoro-de-coreml`    | iOS             | 32495673  | `9058680cf86f7074b11955002eb83754426b09e6b90d614de67750d6eda270c8` |
| `kokoro-de-coreml.1.synthesizer.pte`            | `kokoro-de-coreml`    | iOS             | 139256629 | `4513c4184c961a737c6145fc5fb1b390807813162ed8a5c988c27e9f259c3a2e` |
| `kokoro-de-coreml.1.phonemizer_de.pte`          | `kokoro-de-coreml`    | iOS             | 7128528   | `1af5e3183fe5102d719290ad793c7c7f4bd1efecc55d121b6036d8394d157c9d` |
| `kokoro-de-coreml.1.df_anna.bin`                | `kokoro-de-coreml`    | iOS             | 522240    | `d583ccff3cdca2f7fae535cb998ac07e9fcb90f09737b9a41fa2734ec44a8f0b` |
| `kokoro-de-coreml.1.LICENSE`                    | `kokoro-de-coreml`    | iOS             | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-de-coreml.1.LICENSE-Phonemis`           | `kokoro-de-coreml`    | iOS             | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-de-coreml.1.NOTICE`                     | `kokoro-de-coreml`    | iOS             | 987       | `27b2712d95feb2353a02b0d0739be8a9361e6fb4e4bca9dd67d7f1f177be978f` |
| `kokoro-de-int8.1.duration_predictor.pte`       | `kokoro-de-int8`      | Android         | 55731144  | `ad89eba451a83a5801ddb6aab03e34a56bf4781259c0bdf9df10ac9b6daca99b` |
| `kokoro-de-int8.1.synthesizer.pte`              | `kokoro-de-int8`      | Android         | 122954864 | `0a3fc2f59cfc69ccfaa284412d029da05ad0eeb1c39022594bfbf44b4b3307e2` |
| `kokoro-de-int8.1.phonemizer_de.pte`            | `kokoro-de-int8`      | Android         | 7128528   | `1af5e3183fe5102d719290ad793c7c7f4bd1efecc55d121b6036d8394d157c9d` |
| `kokoro-de-int8.1.df_anna.bin`                  | `kokoro-de-int8`      | Android         | 522240    | `d583ccff3cdca2f7fae535cb998ac07e9fcb90f09737b9a41fa2734ec44a8f0b` |
| `kokoro-de-int8.1.LICENSE`                      | `kokoro-de-int8`      | Android         | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-de-int8.1.LICENSE-Phonemis`             | `kokoro-de-int8`      | Android         | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-de-int8.1.NOTICE`                       | `kokoro-de-int8`      | Android         | 987       | `27b2712d95feb2353a02b0d0739be8a9361e6fb4e4bca9dd67d7f1f177be978f` |
| `kokoro-pl-coreml.1.duration_predictor.pte`     | `kokoro-pl-coreml`    | iOS             | 32495673  | `23400013343da03d3d7c0abc5cdf6d335342026dfc85eb9e37cef99ef365c5bf` |
| `kokoro-pl-coreml.1.synthesizer.pte`            | `kokoro-pl-coreml`    | iOS             | 139256629 | `4862ea543d3a92231ced34d4ae2b0b422ec06aeefadd8d443fb3f17e0e82e545` |
| `kokoro-pl-coreml.1.phonemizer_pl.pte`          | `kokoro-pl-coreml`    | iOS             | 7128528   | `6cb4f0940b3ab0537aac16e9378145161d1d7fbe37cbf398ac431fd61af6b6e7` |
| `kokoro-pl-coreml.1.pm_mateusz.bin`             | `kokoro-pl-coreml`    | iOS             | 522240    | `dc8f2919ede945e6962310b5204b912e64689d5698c571822bf75ad704870cb4` |
| `kokoro-pl-coreml.1.LICENSE`                    | `kokoro-pl-coreml`    | iOS             | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-pl-coreml.1.LICENSE-Phonemis`           | `kokoro-pl-coreml`    | iOS             | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-pl-coreml.1.NOTICE`                     | `kokoro-pl-coreml`    | iOS             | 1020      | `a075147418892c9035c0d066eaed4f2669c9547f91d6fa22620a875040737dc7` |
| `kokoro-pl-int8.1.duration_predictor.pte`       | `kokoro-pl-int8`      | Android         | 55731144  | `865a7792fdcc0a2cbc206b097fb4c7e25aeac0dbb02253de5bfb11d9aced3799` |
| `kokoro-pl-int8.1.synthesizer.pte`              | `kokoro-pl-int8`      | Android         | 122954864 | `c88101db01df514a28a071fb4714eb82b7405569ecdb35fb89657b593de71064` |
| `kokoro-pl-int8.1.phonemizer_pl.pte`            | `kokoro-pl-int8`      | Android         | 7128528   | `6cb4f0940b3ab0537aac16e9378145161d1d7fbe37cbf398ac431fd61af6b6e7` |
| `kokoro-pl-int8.1.pm_mateusz.bin`               | `kokoro-pl-int8`      | Android         | 522240    | `dc8f2919ede945e6962310b5204b912e64689d5698c571822bf75ad704870cb4` |
| `kokoro-pl-int8.1.LICENSE`                      | `kokoro-pl-int8`      | Android         | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-pl-int8.1.LICENSE-Phonemis`             | `kokoro-pl-int8`      | Android         | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-pl-int8.1.NOTICE`                       | `kokoro-pl-int8`      | Android         | 1020      | `a075147418892c9035c0d066eaed4f2669c9547f91d6fa22620a875040737dc7` |
| `kokoro-model-coreml.1.duration_predictor.pte`  | `kokoro-model-coreml` | iOS             | 32501419  | `c6ff4b7436bb0a804e7d03fc1486fe7881b7409f811278ba512e9bd1df7342f4` |
| `kokoro-model-coreml.1.synthesizer.pte`         | `kokoro-model-coreml` | iOS             | 139259326 | `27f842cd7a41c35f174bdfe44152cdb5543c94d9f398879964df1d204186f21b` |
| `kokoro-model-coreml.1.LICENSE`                 | `kokoro-model-coreml` | iOS             | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-model-coreml.1.NOTICE`                  | `kokoro-model-coreml` | iOS             | 442       | `92f508cf9f702e06fa1568922ffe4a8192e3f8ab7a902e5befc8b850c8c4124d` |
| `kokoro-model-int8.1.duration_predictor.pte`    | `kokoro-model-int8`   | Android         | 55731144  | `56af92db085e6ba8353515e7cfd9dd1259d3f8bd9a5285f05f555e338804bd35` |
| `kokoro-model-int8.1.synthesizer.pte`           | `kokoro-model-int8`   | Android         | 122954864 | `371434294d39a45de9ef54104c3f41b2e5411c074018abc713f96b2ca6d32155` |
| `kokoro-model-int8.1.LICENSE`                   | `kokoro-model-int8`   | Android         | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-model-int8.1.NOTICE`                    | `kokoro-model-int8`   | Android         | 442       | `92f508cf9f702e06fa1568922ffe4a8192e3f8ab7a902e5befc8b850c8c4124d` |
| `vieneu-vi-fp16.3.vieneu_lm.pte`                | `vieneu-vi-fp16`      | iOS and Android | 299033600 | `98bc6c0ff5fbe75a2d0b963499a369cddb8a64780a93272ee477b5f04e92cb21` |
| `vieneu-vi-fp16.3.moss_decoder_coreml_fp16.pte` | `vieneu-vi-fp16`      | iOS             | 23457078  | `b81980a6518346a46d33ae6a8f7c87d990d4e9db87fc91944c68f3b8bc313dc8` |
| `vieneu-vi-fp16.3.moss_decoder_cpu_fp16.pte`    | `vieneu-vi-fp16`      | Android         | 23656704  | `e1b28e6291c52d8cda2bc54cbe346634891d820603b62ed9cb04906d7faa3cd9` |
| `vieneu-vi-fp16.3.vieneu_config.json`           | `vieneu-vi-fp16`      | iOS and Android | 759       | `d4b59b999d91141598bd2d2538af6b78aa447b82b3835b9205cd8d01b3626571` |
| `vieneu-vi-fp16.3.vieneu_voices.json`           | `vieneu-vi-fp16`      | iOS and Android | 172088    | `f1e662fc3f42c8dc1e7b22665a138098e799cff0a185ba98e5179ee64a8beab0` |
| `vieneu-vi-fp16.3.vieneu_tokenizer.json`        | `vieneu-vi-fp16`      | iOS and Android | 8071      | `50e46581664097dd722d5871137d40bbc26bbc9d99813b42b5d4789f53e0c01d` |
| `vieneu-vi-fp16.3.sea_g2p.bin`                  | `vieneu-vi-fp16`      | iOS and Android | 50090973  | `707c1d8952c41ac6e1d89d2d246a4cf4de8cf7649d74aecb1493c52a5168a498` |
| `vieneu-vi-fp16.3.LICENSE`                      | `vieneu-vi-fp16`      | iOS and Android | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `vieneu-vi-fp16.3.NOTICE`                       | `vieneu-vi-fp16`      | iOS and Android | 243       | `7dbb4a1844dc6642444ac2e0e809897cdd12e6ef280dfc12364459dbbf9dd721` |
| `vieneu-vi-int8.3.vieneu_lm.pte`                | `vieneu-vi-int8`      | iOS and Android | 263604992 | `d71130beae12572e512d4840c1032eda674f9ef937987adf0eadc6bef2d4bf3a` |
| `vieneu-vi-int8.3.moss_decoder_coreml_fp16.pte` | `vieneu-vi-int8`      | iOS             | 23457078  | `b81980a6518346a46d33ae6a8f7c87d990d4e9db87fc91944c68f3b8bc313dc8` |
| `vieneu-vi-int8.3.moss_decoder_cpu_fp16.pte`    | `vieneu-vi-int8`      | Android         | 23656704  | `e1b28e6291c52d8cda2bc54cbe346634891d820603b62ed9cb04906d7faa3cd9` |
| `vieneu-vi-int8.3.vieneu_config.json`           | `vieneu-vi-int8`      | iOS and Android | 759       | `d4b59b999d91141598bd2d2538af6b78aa447b82b3835b9205cd8d01b3626571` |
| `vieneu-vi-int8.3.vieneu_voices.json`           | `vieneu-vi-int8`      | iOS and Android | 172088    | `f1e662fc3f42c8dc1e7b22665a138098e799cff0a185ba98e5179ee64a8beab0` |
| `vieneu-vi-int8.3.vieneu_tokenizer.json`        | `vieneu-vi-int8`      | iOS and Android | 8071      | `50e46581664097dd722d5871137d40bbc26bbc9d99813b42b5d4789f53e0c01d` |
| `vieneu-vi-int8.3.sea_g2p.bin`                  | `vieneu-vi-int8`      | iOS and Android | 50090973  | `707c1d8952c41ac6e1d89d2d246a4cf4de8cf7649d74aecb1493c52a5168a498` |
| `vieneu-vi-int8.3.LICENSE`                      | `vieneu-vi-int8`      | iOS and Android | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `vieneu-vi-int8.3.NOTICE`                       | `vieneu-vi-int8`      | iOS and Android | 243       | `7dbb4a1844dc6642444ac2e0e809897cdd12e6ef280dfc12364459dbbf9dd721` |
| `models.json`                                   | -                     | iOS and Android | 32150     | `dd502459ca796beb294e1d42141e09e5fcdd2525598a585015aab074da1eb533` |

## The release `v3`

The release `v3` holds version 2 of 13 Kokoro packs and version 4 of 2 VieNeu packs. It also holds the manifest `models.json`. It has 111 assets with 1,916,804,634 bytes in all. The file `v3/models.json` of this repository holds its manifest.

| Pack                       | Version | Assets | Bytes      |
| -------------------------- | ------- | ------ | ---------- |
| `kokoro-en-us`             | 2       | 9      | 15726074   |
| `kokoro-en-gb`             | 2       | 8      | 15613764   |
| `kokoro-es`                | 2       | 7      | 8186337    |
| `kokoro-fr`                | 2       | 6      | 7664725    |
| `kokoro-it`                | 2       | 7      | 8186646    |
| `kokoro-pt-br`             | 2       | 6      | 8186184    |
| `kokoro-zh`                | 2       | 13     | 13772821   |
| `kokoro-de-coreml`         | 2       | 7      | 179416474  |
| `kokoro-de-int8`           | 2       | 7      | 186350180  |
| `kokoro-pl-coreml`         | 2       | 7      | 179416507  |
| `kokoro-pl-int8`           | 2       | 7      | 186350213  |
| `kokoro-model-coreml`      | 2       | 4      | 171772539  |
| `kokoro-model-int8`        | 2       | 4      | 178697802  |
| `vieneu-vi-fp16`           | 4       | 9      | 396430863  |
| `vieneu-vi-int8`           | 4       | 9      | 361002255  |
| The manifest `models.json` | -       | 1      | 31250      |
| All                        | -       | 111    | 1916804634 |

The column Platforms gives the entries of the manifest that list the asset.

| Asset                                           | Pack                  | Platforms       | Bytes     | SHA-256                                                            |
| ----------------------------------------------- | --------------------- | --------------- | --------- | ------------------------------------------------------------------ |
| `kokoro-en-us.2.lexicon.json`                   | `kokoro-en-us`        | iOS and Android | 6254348   | `b29e9c13190cf211979e8d9c38258cc1cb8e701e5ca1102a0c1f00acd4f55f8e` |
| `kokoro-en-us.2.phonemizer_en_us.pte`           | `kokoro-en-us`        | iOS and Android | 7128528   | `3b066bc3188d2541b8f991005bfef0936e3b4fc2d27755bf788712e35dc951d1` |
| `kokoro-en-us.2.tags.json`                      | `kokoro-en-us`        | iOS and Android | 761772    | `2cb4225dee01a3be4b6ccf30a1a653312906ae6a78c4b3fc2d470f1453885c3a` |
| `kokoro-en-us.2.af_heart.bin`                   | `kokoro-en-us`        | iOS and Android | 522240    | `d583ccff3cdca2f7fae535cb998ac07e9fcb90f09737b9a41fa2734ec44a8f0b` |
| `kokoro-en-us.2.af_bella.bin`                   | `kokoro-en-us`        | iOS and Android | 522240    | `f69d836209b78eb8c66e75e3cda491e26ea838a3674257e9d4e5703cbaf55c8b` |
| `kokoro-en-us.2.am_michael.bin`                 | `kokoro-en-us`        | iOS and Android | 522240    | `1d1f21dd8da39c30705cd4c75d039d265e9bc4a2a93ed09bc9e1b1225eb95ba1` |
| `kokoro-en-us.2.LICENSE`                        | `kokoro-en-us`        | iOS and Android | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-en-us.2.LICENSE-Phonemis`               | `kokoro-en-us`        | iOS and Android | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-en-us.2.NOTICE`                         | `kokoro-en-us`        | iOS and Android | 2284      | `42714cd07f682e5227630fb0d42c6e5d451db63d605dfaad73f75324b686f603` |
| `kokoro-en-gb.2.lexicon.json`                   | `kokoro-en-gb`        | iOS and Android | 6664571   | `f4ad98b7725c681be79df533288e20df71db40a89d0cfdead2192f0d61449399` |
| `kokoro-en-gb.2.phonemizer_en_gb.pte`           | `kokoro-en-gb`        | iOS and Android | 7128528   | `6dc0439d20429194234d2acd4b171328e6dc35d5bfe036c023492878591e468b` |
| `kokoro-en-gb.2.tags.json`                      | `kokoro-en-gb`        | iOS and Android | 761772    | `2cb4225dee01a3be4b6ccf30a1a653312906ae6a78c4b3fc2d470f1453885c3a` |
| `kokoro-en-gb.2.bf_emma.bin`                    | `kokoro-en-gb`        | iOS and Android | 522240    | `669fe0647f9dd04fcab92f1439a40eeb4c8b4ab1f82e4996fe3d918ce4a63b73` |
| `kokoro-en-gb.2.bm_daniel.bin`                  | `kokoro-en-gb`        | iOS and Android | 522240    | `6b3194bbceffb746733cbc22c8f593dd44e401a71d53895a2dca891bc595a1e8` |
| `kokoro-en-gb.2.LICENSE`                        | `kokoro-en-gb`        | iOS and Android | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-en-gb.2.LICENSE-Phonemis`               | `kokoro-en-gb`        | iOS and Android | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-en-gb.2.NOTICE`                         | `kokoro-en-gb`        | iOS and Android | 1991      | `0d9143a84d62088492d999dde8024cdd589bb11d9e0d21698d817ab700019521` |
| `kokoro-es.2.lexicon.json`                      | `kokoro-es`           | iOS and Android | 15        | `15fec40a82ec5d74b9311084a12644f0386754ca2ebab9cd14de07e10d9a2071` |
| `kokoro-es.2.phonemizer_es.pte`                 | `kokoro-es`           | iOS and Android | 7128528   | `6aca4ef0c98eba7807f5667b07e7ffcaa6d347917b99d4a37875365cc61cf67d` |
| `kokoro-es.2.ef_dora.bin`                       | `kokoro-es`           | iOS and Android | 522240    | `f66ec66bd295acb18372e37008533a9a3228483ccd294e7538d5d9294ac9a532` |
| `kokoro-es.2.em_alex.bin`                       | `kokoro-es`           | iOS and Android | 522240    | `27809e9eafdcbcfff90a3016c697568676531de2a2c39cee29c96c7bd6b83e95` |
| `kokoro-es.2.LICENSE`                           | `kokoro-es`           | iOS and Android | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-es.2.LICENSE-Phonemis`                  | `kokoro-es`           | iOS and Android | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-es.2.NOTICE`                            | `kokoro-es`           | iOS and Android | 892       | `9a7003f4acb9ed814615c0b9b9a1d93a1c189be9d09290dc1a8e2d0897b53f24` |
| `kokoro-fr.2.lexicon.json`                      | `kokoro-fr`           | iOS and Android | 678       | `45046e48c30815bcba450a46b3179fa26ff840cb1daf624f6d390435a93fb5c9` |
| `kokoro-fr.2.phonemizer_fr.pte`                 | `kokoro-fr`           | iOS and Android | 7128528   | `c0ff65b3d4fba8c73e90bf9a9120f5348f6911c2120cf59f4d5f4b389b240e63` |
| `kokoro-fr.2.ff_siwis.bin`                      | `kokoro-fr`           | iOS and Android | 522240    | `a35f5675ad08948e326ae75fd0ea16ba5d0042e4f76b5f3d1df77d0a48c54861` |
| `kokoro-fr.2.LICENSE`                           | `kokoro-fr`           | iOS and Android | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-fr.2.LICENSE-Phonemis`                  | `kokoro-fr`           | iOS and Android | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-fr.2.NOTICE`                            | `kokoro-fr`           | iOS and Android | 857       | `efef125128189efbd769444141a629ab51dc7a670538f3835ce07c669587959a` |
| `kokoro-it.2.lexicon.json`                      | `kokoro-it`           | iOS and Android | 340       | `7739411d35d2fe0158dae8db3fd8155fd89d1d0d0174796e038c2753a9606a5c` |
| `kokoro-it.2.phonemizer_it.pte`                 | `kokoro-it`           | iOS and Android | 7128528   | `f75baa6c9bae2a12fd7028f9445ea1582a6db216e1b7bda0383853f9021f22d8` |
| `kokoro-it.2.if_sara.bin`                       | `kokoro-it`           | iOS and Android | 522240    | `409b69248798fcdc2542330c76953d230710f19b057e59cb82fdc3c4cf71265c` |
| `kokoro-it.2.im_nicola.bin`                     | `kokoro-it`           | iOS and Android | 522240    | `bc578e510d52a96d6940d46f12e96d7b3df00905dbea075113226d100e6e1ab0` |
| `kokoro-it.2.LICENSE`                           | `kokoro-it`           | iOS and Android | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-it.2.LICENSE-Phonemis`                  | `kokoro-it`           | iOS and Android | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-it.2.NOTICE`                            | `kokoro-it`           | iOS and Android | 876       | `7737e5501b045f45f4e1e068c70cbc17ab1f05d55e14c2926cf72a41c6bde969` |
| `kokoro-pt-br.2.phonemizer_pt.pte`              | `kokoro-pt-br`        | iOS and Android | 7128528   | `1034add2800a49af39c9d1daa563fd0b1ec5b19c2174bec6b6159ffac0b43b9d` |
| `kokoro-pt-br.2.pf_dora.bin`                    | `kokoro-pt-br`        | iOS and Android | 522240    | `3da7b5b2d91847ebf5646f57631af6ececae3c29a89cd300f06edf9aa6cfe9ee` |
| `kokoro-pt-br.2.pm_santa.bin`                   | `kokoro-pt-br`        | iOS and Android | 522240    | `8b012db3185778afe2e45a62cbad69db73021774fe68dda634bcc748a982eede` |
| `kokoro-pt-br.2.LICENSE`                        | `kokoro-pt-br`        | iOS and Android | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-pt-br.2.LICENSE-Phonemis`               | `kokoro-pt-br`        | iOS and Android | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-pt-br.2.NOTICE`                         | `kokoro-pt-br`        | iOS and Android | 754       | `56c9915a88ace1ba7ec0000a72f151ec3be19b9e4541e19016deb1be57303336` |
| `kokoro-zh.2.lexicon.json`                      | `kokoro-zh`           | iOS and Android | 2334963   | `f43304c9c2426545f8491c89ba235bab9e5bd740fdd42c4eeaca6df216f20735` |
| `kokoro-zh.2.segmenter.json`                    | `kokoro-zh`           | iOS and Android | 8288194   | `4079bc04a9028e7fb0e7b015a327b5c65301feb3069d4ba391ff823fa357c200` |
| `kokoro-zh.2.zf_xiaobei.bin`                    | `kokoro-zh`           | iOS and Android | 522240    | `5dde6e1c9c4f12c8b327bc29c0cee361a23b52b952c04636858ba637ec66e640` |
| `kokoro-zh.2.zf_xiaoyi.bin`                     | `kokoro-zh`           | iOS and Android | 522240    | `bc1555c5c486099196ac254bae5e0bb543c121952a3092f50b7d8724f1bc36b3` |
| `kokoro-zh.2.zm_yunjian.bin`                    | `kokoro-zh`           | iOS and Android | 522240    | `de48a00bdbf3649f07162269a2b6e0513604389bfac8a2e6c75cb34b323ad6fa` |
| `kokoro-zh.2.zm_yunxi.bin`                      | `kokoro-zh`           | iOS and Android | 522240    | `7243892fb4e560d47014090ddf010f8b8b790f3c6b029ff82b2ac06aa4e27c8b` |
| `kokoro-zh.2.zm_yunxia.bin`                     | `kokoro-zh`           | iOS and Android | 522240    | `6b2b8fc15b3df19a368daebe5c581c7fabf433ee5b8a17ffd6b3d723cff8936d` |
| `kokoro-zh.2.zm_yunyang.bin`                    | `kokoro-zh`           | iOS and Android | 522240    | `261e2c89470534dbbcb8fd98b8fdc495ec94063d9bb6c8277f7be43cccba3f42` |
| `kokoro-zh.2.LICENSE`                           | `kokoro-zh`           | iOS and Android | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-zh.2.LICENSE-Phonemis`                  | `kokoro-zh`           | iOS and Android | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-zh.2.LICENSE-jieba`                     | `kokoro-zh`           | iOS and Android | 1075      | `18ba0984839f85853b29fadaf992f7dba8fd0ca0fbeae34de2b8735222dc7a37` |
| `kokoro-zh.2.LICENSE-pypinyin`                  | `kokoro-zh`           | iOS and Android | 1105      | `1e6c90014b4912815c296ee64bb6f6280af47e6d4c5d80e86232dfc5defe764c` |
| `kokoro-zh.2.NOTICE`                            | `kokoro-zh`           | iOS and Android | 1622      | `846250e3d07013d49b31fbe3a7425aaffc03da600cb57248568c5e4a37927a55` |
| `kokoro-de-coreml.2.duration_predictor.pte`     | `kokoro-de-coreml`    | iOS             | 32495673  | `9058680cf86f7074b11955002eb83754426b09e6b90d614de67750d6eda270c8` |
| `kokoro-de-coreml.2.synthesizer.pte`            | `kokoro-de-coreml`    | iOS             | 139256629 | `4513c4184c961a737c6145fc5fb1b390807813162ed8a5c988c27e9f259c3a2e` |
| `kokoro-de-coreml.2.phonemizer_de.pte`          | `kokoro-de-coreml`    | iOS             | 7128528   | `1af5e3183fe5102d719290ad793c7c7f4bd1efecc55d121b6036d8394d157c9d` |
| `kokoro-de-coreml.2.df_anna.bin`                | `kokoro-de-coreml`    | iOS             | 522240    | `d583ccff3cdca2f7fae535cb998ac07e9fcb90f09737b9a41fa2734ec44a8f0b` |
| `kokoro-de-coreml.2.LICENSE`                    | `kokoro-de-coreml`    | iOS             | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-de-coreml.2.LICENSE-Phonemis`           | `kokoro-de-coreml`    | iOS             | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-de-coreml.2.NOTICE`                     | `kokoro-de-coreml`    | iOS             | 982       | `ec96cd9cbe1586d28de2cb92877c086648845a94774610f9c568a5668380774f` |
| `kokoro-de-int8.2.duration_predictor.pte`       | `kokoro-de-int8`      | Android         | 55731144  | `ad89eba451a83a5801ddb6aab03e34a56bf4781259c0bdf9df10ac9b6daca99b` |
| `kokoro-de-int8.2.synthesizer.pte`              | `kokoro-de-int8`      | Android         | 122954864 | `0a3fc2f59cfc69ccfaa284412d029da05ad0eeb1c39022594bfbf44b4b3307e2` |
| `kokoro-de-int8.2.phonemizer_de.pte`            | `kokoro-de-int8`      | Android         | 7128528   | `1af5e3183fe5102d719290ad793c7c7f4bd1efecc55d121b6036d8394d157c9d` |
| `kokoro-de-int8.2.df_anna.bin`                  | `kokoro-de-int8`      | Android         | 522240    | `d583ccff3cdca2f7fae535cb998ac07e9fcb90f09737b9a41fa2734ec44a8f0b` |
| `kokoro-de-int8.2.LICENSE`                      | `kokoro-de-int8`      | Android         | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-de-int8.2.LICENSE-Phonemis`             | `kokoro-de-int8`      | Android         | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-de-int8.2.NOTICE`                       | `kokoro-de-int8`      | Android         | 982       | `ec96cd9cbe1586d28de2cb92877c086648845a94774610f9c568a5668380774f` |
| `kokoro-pl-coreml.2.duration_predictor.pte`     | `kokoro-pl-coreml`    | iOS             | 32495673  | `23400013343da03d3d7c0abc5cdf6d335342026dfc85eb9e37cef99ef365c5bf` |
| `kokoro-pl-coreml.2.synthesizer.pte`            | `kokoro-pl-coreml`    | iOS             | 139256629 | `4862ea543d3a92231ced34d4ae2b0b422ec06aeefadd8d443fb3f17e0e82e545` |
| `kokoro-pl-coreml.2.phonemizer_pl.pte`          | `kokoro-pl-coreml`    | iOS             | 7128528   | `6cb4f0940b3ab0537aac16e9378145161d1d7fbe37cbf398ac431fd61af6b6e7` |
| `kokoro-pl-coreml.2.pm_mateusz.bin`             | `kokoro-pl-coreml`    | iOS             | 522240    | `dc8f2919ede945e6962310b5204b912e64689d5698c571822bf75ad704870cb4` |
| `kokoro-pl-coreml.2.LICENSE`                    | `kokoro-pl-coreml`    | iOS             | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-pl-coreml.2.LICENSE-Phonemis`           | `kokoro-pl-coreml`    | iOS             | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-pl-coreml.2.NOTICE`                     | `kokoro-pl-coreml`    | iOS             | 1015      | `c8c9cb1e893936cb3baf6990f413dc92e1c0394f524a1ab2e2c7d7a133c11edb` |
| `kokoro-pl-int8.2.duration_predictor.pte`       | `kokoro-pl-int8`      | Android         | 55731144  | `865a7792fdcc0a2cbc206b097fb4c7e25aeac0dbb02253de5bfb11d9aced3799` |
| `kokoro-pl-int8.2.synthesizer.pte`              | `kokoro-pl-int8`      | Android         | 122954864 | `c88101db01df514a28a071fb4714eb82b7405569ecdb35fb89657b593de71064` |
| `kokoro-pl-int8.2.phonemizer_pl.pte`            | `kokoro-pl-int8`      | Android         | 7128528   | `6cb4f0940b3ab0537aac16e9378145161d1d7fbe37cbf398ac431fd61af6b6e7` |
| `kokoro-pl-int8.2.pm_mateusz.bin`               | `kokoro-pl-int8`      | Android         | 522240    | `dc8f2919ede945e6962310b5204b912e64689d5698c571822bf75ad704870cb4` |
| `kokoro-pl-int8.2.LICENSE`                      | `kokoro-pl-int8`      | Android         | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-pl-int8.2.LICENSE-Phonemis`             | `kokoro-pl-int8`      | Android         | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-pl-int8.2.NOTICE`                       | `kokoro-pl-int8`      | Android         | 1015      | `c8c9cb1e893936cb3baf6990f413dc92e1c0394f524a1ab2e2c7d7a133c11edb` |
| `kokoro-model-coreml.2.duration_predictor.pte`  | `kokoro-model-coreml` | iOS             | 32501419  | `c6ff4b7436bb0a804e7d03fc1486fe7881b7409f811278ba512e9bd1df7342f4` |
| `kokoro-model-coreml.2.synthesizer.pte`         | `kokoro-model-coreml` | iOS             | 139259326 | `27f842cd7a41c35f174bdfe44152cdb5543c94d9f398879964df1d204186f21b` |
| `kokoro-model-coreml.2.LICENSE`                 | `kokoro-model-coreml` | iOS             | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-model-coreml.2.NOTICE`                  | `kokoro-model-coreml` | iOS             | 437       | `079dabf9b8caec70ebdf9cf6a9ea0055c304671ea5d77992660d3306a338be1f` |
| `kokoro-model-int8.2.duration_predictor.pte`    | `kokoro-model-int8`   | Android         | 55731144  | `56af92db085e6ba8353515e7cfd9dd1259d3f8bd9a5285f05f555e338804bd35` |
| `kokoro-model-int8.2.synthesizer.pte`           | `kokoro-model-int8`   | Android         | 122954864 | `371434294d39a45de9ef54104c3f41b2e5411c074018abc713f96b2ca6d32155` |
| `kokoro-model-int8.2.LICENSE`                   | `kokoro-model-int8`   | Android         | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-model-int8.2.NOTICE`                    | `kokoro-model-int8`   | Android         | 437       | `079dabf9b8caec70ebdf9cf6a9ea0055c304671ea5d77992660d3306a338be1f` |
| `vieneu-vi-fp16.4.vieneu_lm.pte`                | `vieneu-vi-fp16`      | iOS and Android | 299033600 | `98bc6c0ff5fbe75a2d0b963499a369cddb8a64780a93272ee477b5f04e92cb21` |
| `vieneu-vi-fp16.4.moss_decoder_coreml_fp16.pte` | `vieneu-vi-fp16`      | iOS             | 23457078  | `b81980a6518346a46d33ae6a8f7c87d990d4e9db87fc91944c68f3b8bc313dc8` |
| `vieneu-vi-fp16.4.moss_decoder_cpu_fp16.pte`    | `vieneu-vi-fp16`      | Android         | 23656704  | `e1b28e6291c52d8cda2bc54cbe346634891d820603b62ed9cb04906d7faa3cd9` |
| `vieneu-vi-fp16.4.vieneu_config.json`           | `vieneu-vi-fp16`      | iOS and Android | 759       | `d4b59b999d91141598bd2d2538af6b78aa447b82b3835b9205cd8d01b3626571` |
| `vieneu-vi-fp16.4.vieneu_voices.json`           | `vieneu-vi-fp16`      | iOS and Android | 172088    | `f1e662fc3f42c8dc1e7b22665a138098e799cff0a185ba98e5179ee64a8beab0` |
| `vieneu-vi-fp16.4.vieneu_tokenizer.json`        | `vieneu-vi-fp16`      | iOS and Android | 8071      | `50e46581664097dd722d5871137d40bbc26bbc9d99813b42b5d4789f53e0c01d` |
| `vieneu-vi-fp16.4.sea_g2p.bin`                  | `vieneu-vi-fp16`      | iOS and Android | 50090973  | `707c1d8952c41ac6e1d89d2d246a4cf4de8cf7649d74aecb1493c52a5168a498` |
| `vieneu-vi-fp16.4.LICENSE`                      | `vieneu-vi-fp16`      | iOS and Android | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `vieneu-vi-fp16.4.NOTICE`                       | `vieneu-vi-fp16`      | iOS and Android | 233       | `eda06556e8d6560af96a8a79d75ce97956315ba17556452a0ddb84cb49450848` |
| `vieneu-vi-int8.4.vieneu_lm.pte`                | `vieneu-vi-int8`      | iOS and Android | 263604992 | `d71130beae12572e512d4840c1032eda674f9ef937987adf0eadc6bef2d4bf3a` |
| `vieneu-vi-int8.4.moss_decoder_coreml_fp16.pte` | `vieneu-vi-int8`      | iOS             | 23457078  | `b81980a6518346a46d33ae6a8f7c87d990d4e9db87fc91944c68f3b8bc313dc8` |
| `vieneu-vi-int8.4.moss_decoder_cpu_fp16.pte`    | `vieneu-vi-int8`      | Android         | 23656704  | `e1b28e6291c52d8cda2bc54cbe346634891d820603b62ed9cb04906d7faa3cd9` |
| `vieneu-vi-int8.4.vieneu_config.json`           | `vieneu-vi-int8`      | iOS and Android | 759       | `d4b59b999d91141598bd2d2538af6b78aa447b82b3835b9205cd8d01b3626571` |
| `vieneu-vi-int8.4.vieneu_voices.json`           | `vieneu-vi-int8`      | iOS and Android | 172088    | `f1e662fc3f42c8dc1e7b22665a138098e799cff0a185ba98e5179ee64a8beab0` |
| `vieneu-vi-int8.4.vieneu_tokenizer.json`        | `vieneu-vi-int8`      | iOS and Android | 8071      | `50e46581664097dd722d5871137d40bbc26bbc9d99813b42b5d4789f53e0c01d` |
| `vieneu-vi-int8.4.sea_g2p.bin`                  | `vieneu-vi-int8`      | iOS and Android | 50090973  | `707c1d8952c41ac6e1d89d2d246a4cf4de8cf7649d74aecb1493c52a5168a498` |
| `vieneu-vi-int8.4.LICENSE`                      | `vieneu-vi-int8`      | iOS and Android | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `vieneu-vi-int8.4.NOTICE`                       | `vieneu-vi-int8`      | iOS and Android | 233       | `eda06556e8d6560af96a8a79d75ce97956315ba17556452a0ddb84cb49450848` |
| `models.json`                                   | -                     | iOS and Android | 31250     | `d3a661e2ec6feb1ce69bde87a07545f896d88aec8f86a6d77e862861042814d0` |
