# corefledge-models

Model files converted for use with CoreFledge. Nothing here is original work: each pack is a published model,
converted once to the format the server's model worker loads, and offered as release assets so that a server can
download it. A server checks every file against the SHA-256 in its package's manifest before using it.

## Translation (OPUS-MT, CTranslate2)

The models are by the Language Technology Research Group at the University of Helsinki (Helsinki-NLP), published
under the Apache License 2.0 (see `LICENSE`). They were converted with CTranslate2's Transformers converter
(ctranslate2 4.9.3, transformers 4.57.6, torch 2.16.0+cpu), quantization int8. No weights were changed otherwise.

| Release | Pack | Source | Source revision |
|---|---|---|---|
| `mt-opus-en-fr-v1` | Translation English to French | https://huggingface.co/Helsinki-NLP/opus-mt-en-fr | `dd7f6540a7a48a7f4db59e5c0b9c42c8eea67f18` |
| `mt-opus-fr-en-v1` | Translation French to English | https://huggingface.co/Helsinki-NLP/opus-mt-fr-en | `c4aed37b318c763fd177aa449b44e3b783cc6c02` |
| `mt-opus-en-es-v1` | Translation English to Spanish | https://huggingface.co/Helsinki-NLP/opus-mt-en-es | `5bc4493d463cf000c1f0b50f8d56886a392ed4ab` |
| `mt-opus-es-en-v1` | Translation Spanish to English | https://huggingface.co/Helsinki-NLP/opus-mt-es-en | `c96e2c5399ebfae4fc43d9669556b9afa74bb69d` |

## Checksums (SHA-256)

### mt-opus-en-fr-v1

```
8f6496adfc930cbfecbe8281112197705c488fab47d34b4829b06d7f478909af  config.json
236b63e3029611a328693d704067ebdd75b800e5b3011cdec3dad4287fd29a36  model.bin
a157eb51a42817dd1ae4bc46cecf66e591ab32641df936da292bd09f2728631b  shared_vocabulary.json
173e9f493a668fe396d599e28d414a201193094e6ffd7a4678e5aab0f6d3d838  source.spm
78d0e717c77053f1c4b856d8661d9cb87c64f083a35418c087b9146300e4f585  target.spm
3492a8555368d21fc116cac84bdf551aee16783413be3afbfe4823de045960cf  tokenizer_config.json
945c604346ce15ce4aff9001001e7f925e336d942c4087017f191871162cbdc4  vocab.json
```

### mt-opus-fr-en-v1

```
8f6496adfc930cbfecbe8281112197705c488fab47d34b4829b06d7f478909af  config.json
8c070c110a94dca4693be7c93ecbfdd09bce99eefbf902b1e7b45cbea2a10fd4  model.bin
a157eb51a42817dd1ae4bc46cecf66e591ab32641df936da292bd09f2728631b  shared_vocabulary.json
78d0e717c77053f1c4b856d8661d9cb87c64f083a35418c087b9146300e4f585  source.spm
173e9f493a668fe396d599e28d414a201193094e6ffd7a4678e5aab0f6d3d838  target.spm
47de9ce87378593016432f8dc657202c03913ab3ce0c15d7f78d51edfc3ff9a3  tokenizer_config.json
945c604346ce15ce4aff9001001e7f925e336d942c4087017f191871162cbdc4  vocab.json
```

### mt-opus-en-es-v1

```
8f6496adfc930cbfecbe8281112197705c488fab47d34b4829b06d7f478909af  config.json
30c5c2de08329c61860777fbe471e2dd413f64adbde543b2848b5ac3b5d6f865  model.bin
040e48c9d00734f48506e052695837720bd1f6aa01c70636cde83038362baf19  shared_vocabulary.json
4dd547c24816a335e7b0b2e63376a8f1b3cbfc671eda5ab808dd44fdadaa8791  source.spm
e236ee6d866b635c0142114f8647f39831f9d92534aa2aad75c942f6a78ad0e3  target.spm
9859e3f8f73e2f50ab3e5cc2de432645347432956df4772d33209a346dd97f3b  tokenizer_config.json
257f346d7a6b2ecceafcca8ba05648ce2fd68dfaf105fb0e913dca7198f3f6d5  vocab.json
```

### mt-opus-es-en-v1

```
8f6496adfc930cbfecbe8281112197705c488fab47d34b4829b06d7f478909af  config.json
44c5adc2c680f27c14c991e5ab7f74f38b41597153f7123bc8f6455f09a3b38b  model.bin
040e48c9d00734f48506e052695837720bd1f6aa01c70636cde83038362baf19  shared_vocabulary.json
e236ee6d866b635c0142114f8647f39831f9d92534aa2aad75c942f6a78ad0e3  source.spm
4dd547c24816a335e7b0b2e63376a8f1b3cbfc671eda5ab808dd44fdadaa8791  target.spm
dd009536f1cd954180a3004be20e9963eaf3d68b485d062ea1b90d3b9ded2bc5  tokenizer_config.json
257f346d7a6b2ecceafcca8ba05648ce2fd68dfaf105fb0e913dca7198f3f6d5  vocab.json
```
