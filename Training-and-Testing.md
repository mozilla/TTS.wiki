TTS can train any language, including different alphabets like [Chinese](https://github.com/mozilla/TTS/issues/58). If the target language is one of the listed languages [here](https://github.com/bootphon/phonemizer), you can enable phoneme based training. We suggest using phonemes for better pronunciation.

TTS also supports multi-GPUs training with gradient averaging.

## Setting up ```config.json```
There are different config files under each sub-module (tts, vocodoer etc.). You need to adopt these files for your run and environment. Even though we provide default parameters, you might need to perform a hyper-parameter search on your dataset for the best performance. Note that each dataset has its unique characteristics, therefore they might perform differently with the same set of hyper-parameters.

## How to Run
Note that `CUDA_VISIBLE_DEVICES` environment variable defines GPU(s) you like to use for your run.

* **Training a New Model:**
```CUDA_VISIBLE_DEVICES="0" python TTS/bin/train_*.py --config_path TTS/*/configs/config.json```

* **Finetuning as Pre-Trained Model:** It continues the training of a previously saved model with the new parameters defined in given
```config.json```. Also, if there is an architectural mismatch between the saved model and the new code, it only initializes compatible layers and randomly initialize the others.

```CUDA_VISIBLE_DEVICES="0" python TTS/bin/train_*.py --config_path TTS/*/configs/config.json --restore_path your/model/path.pth.tar```

* **Resuming a Previous Training:** Following command by default uses all the available GPUs defined by ```CUDA_VISIBLE_DEVICES```.

```CUDA_VISIBLE_DEVICES="0" python TTS/bin/train_*.py --continue_path your/training/folder/```

* **Distributed training:** Following command by default uses all the available GPUs defined by ```CUDA_VISIBLE_DEVICES```.

```CUDA_VISIBLE_DEVICES="0,1,2" python TTS/bin/distribute_*.py --config_path TTS/*/configs/config.json```

## Inspecting Training
Throughout the training, there are different ways to inspect the model performance. On the terminal, you see basic model stats like loss values, step times, gradient norms, etc. However, the best way is to use [Tensorboard](https://github.com/mozilla/TTS/wiki/Tensorboard). If you enable validation iteration (```run_eval``` in config.json), the best way to see your model training is to follow validation losses. The second important indicator is attention alignment. The third and best indicator is to listen to synthesized audios. Keep in mind that all other audio examples, except test audios, are synthesized with teacher forcing. Therefore, test audios are the best performance indicators for real-life model performance.

## Stopping Training
Stop the training, if your model starts to overfit (validation loss increases as training loss stays the same or decreases). Sometimes, the attention module overfits as well without noticing from the loss values. It is observed when the attention alignment is misaligned at test examples but train and validation examples. If your final model does not work well at this stage, you can retrain the model with higher weight decay, larger dataset, or bigger dropout rate.

## Testing Model
Currently, there are two good ways to test your trained model.
* Notebooks: There are notebooks under `notebooks` folder to test your models. Check also our [Colab Notebooks](https://github.com/mozilla/TTS/wiki/TTS-Notebooks-and-Tutorials).
* Server Package: You can run a demo server and test your model on a simple web interface.

## FAQ
If you encounter any issues, first please check the [FAQ](https://github.com/mozilla/TTS/wiki/FAQ).