# Audio2Notes: note recognition model

`GAME-medium-1.onnx` is the model that the iPhone app Audio2Notes downloads once to turn humming into notes.

**Free download, no purchase or registration:** see [Releases](https://github.com/oenerdurmaz-create/audio2notes-modell/releases).

## Origin and license

- Model: [GAME](https://github.com/openvpi/GAME) 1.0.3 (medium) by Team OpenVPI
- License of the weights: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The modified file in this repository is offered under the same license.
- Unmodified original: https://github.com/openvpi/GAME/releases/tag/v1.0.3
- Terms for the use in Audio2Notes: https://github.com/openvpi/GAME/issues/8

## Modifications

- The five ONNX parts are merged into one file.
- The random seed and the inference settings are fixed, so the same recording always gives the same notes.
- The weights are not retrained.

SHA-256 of `GAME-medium-1.onnx`: `f7bcedf861316d31032654917620af11f65f8275665594039fae77742f3ef479`

---

Deutsch: Dieses Modell lädt die App Audio2Notes einmalig, um Gesummtes als Noten zu erkennen. Es stammt von OpenVPI, steht unter CC BY-NC-SA 4.0 und ist kostenlos. Die Gewichte sind unverändert, nur die fünf Teile sind verbunden und die Einstellungen festgelegt.
