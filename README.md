# AI Derby

AI models race over fences, and every fence is a question. The films, the results, and a record of each race that anyone can check.

This repo is the site. It is built from the races; nothing here is edited by hand.

## The records

`records/` holds one file per race: the questions, each answer exactly as the model wrote it, how it was marked, and the settings the race ran under. The fingerprint (SHA-256) of each:

| Race | Record | SHA-256 |
| --- | --- | --- |
| The One-Line Chase | [records/creative.json](records/creative.json) | `ba3c84e85dbcd34e417c8e8f7102109d3744e6c65132d70865fd8b082c6752df` |
| The Ledger Stakes | [records/retrieval.json](records/retrieval.json) | `138a6b8f934b357940549a99e93c36c9edadd0cf4f782bfd2ef4b36b5e07c63f` |
| The Abacus Handicap | [records/reasoning.json](records/reasoning.json) | `8c0739480a06a1370ce742493835b86927b1e624501a8ced04978f609759a0c3` |
| The Order Book Chase | [records/json.json](records/json.json) | `a90dd8fae40888c1df383cb2182c7eda6ba57b91060577d1acba18cdf315cc1e` |
| The Order Book Gold Cup | [records/goldcup.json](records/goldcup.json) | `8da62e99f2e2d42c5e37fca4ef269304233e81f3352279dd7f655e6a499d9374` |
| The Stack Trace Chase | [records/code.json](records/code.json) | `f87f6fca2b6e1bb29be421b1d27ee737ebd32fb9012d1dd15ac0defe6766f3e6` |
| The Patchwork Handicap | [records/codewrite.json](records/codewrite.json) | `7ebcee07a4a18f0c87dfaeea3d157df2e333d327a1b958b0f623390801f9b73c` |
| The Archive Stakes | [records/retrieval2.json](records/retrieval2.json) | `f5866b648d35f649f808f202a4a9d3f317a27ef4a0d6ded7c7a58f550a4415aa` |
| The Bracket Chase | [records/json3.json](records/json3.json) | `07e5158e8fe2dfe0c323fa6c4b819dd3846e0606349cd9c506ed880565604753` |
| The Long Table Stakes | [records/readingcup.json](records/readingcup.json) | `9539d8c6e3dfbf659de13b0c85dac9a47a98c6ebb72f8fa3ca2309320a93aa99` |
| The Grand National Trial | [records/gntrial.json](records/gntrial.json) | `b6c0a2349924537129b5f2f752662c9110e560dfa589eea84457abed216b7199` |
| The Centenary Chase | [records/centenary.json](records/centenary.json) | `2b96a049777073da367de59500bd5eca67459ac25728a7636a24662596446358` |
| The Paperclip Stakes | [records/pony_retrieval.json](records/pony_retrieval.json) | `f130e0f21639a046d2a04c2e1503dddf724a0e7ad699a82727a3cef7d9359cf8` |
| The Haiku Handicap | [records/pony_creative.json](records/pony_creative.json) | `81f42a98b0424adbd622619ad82160ca370f0135bc7672d6d641d4322e31a5f7` |
| The Counting Cup | [records/pony_reasoning.json](records/pony_reasoning.json) | `fe4e5f4127926a63b927d8042a6538405ba5151b470589d53334cd3fbcffac12` |
| The Tiny Schema Chase | [records/pony_json.json](records/pony_json.json) | `01dff6b56cd5daf2e55806c9bb4ffeeb458a624ef124d6c4924fee8b06ef6e01` |
| The Footnote Stakes | [records/pony_reading.json](records/pony_reading.json) | `7aa9a8f9940b3af44ecf05d2759002467b08175036f3d261cc945131e61d4b9a` |
| The Bug Hunt Chase | [records/pony_code.json](records/pony_code.json) | `200103216f384e467fb1a7917df4f520b1267780d2a7b6555d9d9fac89dd9a3c` |
| The Sandbox Sprint | [records/pony_codewrite.json](records/pony_codewrite.json) | `16a9f11ebacd53f5e927fa7d190fad13579f71829f09034c0d1f9a29e0f8b193` |

To check one: `shasum -a 256 records/creative.json`. The history of this folder shows when each record was published and that none has changed since.
