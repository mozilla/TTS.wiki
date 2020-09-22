
## English
| TTS Models        |Dataset | Commit            | Audio Sample  | Details |
| ------------- |:------:|:-----------------:|:--------------|:--------|
| [Tacotron-iter-120K](https://drive.google.com/open?id=1A5Hr6aSvfGgIiE20mBkpzyn3vvbR2APj) |LJSpeech| [bf7590](https://github.com/mozilla/TTS/tree/bf7590) | [link](https://soundcloud.com/user-565970875/sets/september-26-2018-bf7590) | Better for longer sentences |
|[Tacotron-iter-108K](https://drive.google.com/open?id=1cAjRy6jB_3iwRSzkLhD6LutCTOQV28yV)| TWEB | [2810d57](https://github.com/mozilla/TTS/tree/2810d57) | [link](https://soundcloud.com/user-565970875/tweb-example-108k-iters-2810d57) | https://github.com/mozilla/TTS/issues/22 | 
|[Tacotron-iter-185K](https://drive.google.com/open?id=1GU8WGix98WrR3ayjoiirmmbLUZzwg4n0) | LJSpeech | [branch](https://github.com/mozilla/TTS/tree/ljspeech-tacotron-iter-185K) | [link](https://soundcloud.com/user-565970875/sets/ljspeech-model-185k-iters-commit-db7f3d3) | [link](https://github.com/mozilla/TTS/issues/108) |
|[Tacotron2-iter-260K](https://drive.google.com/open?id=1FJRjGDAqWIyZRX4CsppaIPEW8UWXCWzF)|LJSpeech|[branch](https://github.com/mozilla/TTS/tree/Tacotron2-iter-260K-824c091)|[soundcloud](https://soundcloud.com/user-565970875/ljspeech-logistic-wavernn)|[Tacotron2 + WaveRNN (Mixture of Logistic Distributions)](https://github.com/mozilla/TTS/issues/153)|
| [Tacotron2](https://drive.google.com/open?id=10ymOlWHutqTtfDYhIbHULn2IKDKP0O9m) | LJSpeech | [branch](https://github.com/mozilla/TTS/tree/20a6ab3) | [soon to come]() | [details](https://github.com/mozilla/TTS/issues/346) |
| [Tacotron2 with Graves]() (soon) | LJSpeech | [branch](https://github.com/mozilla/TTS/tree/20a6ab3) | [soon to come]() | [details](https://github.com/mozilla/TTS/issues/346)|
|[Tacotron2 DDC](https://drive.google.com/drive/folders/1Y_0PcB7W6apQChXtbt6v3fAiNwVf4ER5?usp=sharing)| LJSpeech | [72a6ac5](https://github.com/mozilla/TTS/tree/72a6ac5) | [voice samples](https://erogol.github.io/ddc-samples/) | Trained with DDC and includes PyTorch, Tensorflow and TFLite models. Check [Colab notebooks](https://github.com/mozilla/TTS/wiki/TTS-Notebooks-and-Tutorials) or [`notebooks`](https://github.com/mozilla/TTS/tree/master/notebooks) folder.|


| Speaker Encoder Models |Dataset | Commit |
| ------------- |:------:|:-----------------:|
|[Speaker-Encoder-iter25k](https://drive.google.com/open?id=1CwXxwm0qKk2lcPL_4EQDirD8XMyvHIqR)| LibriSpeech | ... | 


| Vocoder Models |Dataset | Commit | Details |
| :-------------  |:------:|:------:|:-------|
|[ParallelWaveGAN](https://drive.google.com/drive/folders/1Mnr6pjls5GCNoEB1sXseyC-WLcvnByXE)| LJSpeech | 72a6ac5| Trained using `TTS.vocoder`. It produces better results than MelGAN model but it is slightly slower. Check [`notebooks`](https://github.com/mozilla/TTS/tree/master/notebooks) for testing.|
|[Multi-Band MelGAN](https://drive.google.com/drive/folders/1XeRT0q4zm5gjERJqwmX5w84pMrD00cKD?usp=sharing)| LJSpeech | 72a6ac5| Trained using `TTS.vocoder`. It is the fastest vocoder model. Check [`notebooks`](https://github.com/mozilla/TTS/tree/master/notebooks) for testing.|
|[WaveRNN models](https://github.com/erogol/WaveRNN)|||go to [repo](https://github.com/erogol/WaveRNN) for the models. (Soon to be deprecated)|
|[Full-Band MelGAN](https://drive.google.com/drive/folders/1LKAKOWqtUpiWr2Go3j5DFEFpUoQbW24C?usp=sharing)|LibriTTS|c514628|Trained using ```TTS.vocoder```. Generic vocoder that can sample any voice. Sampling rate 24Khz. To use with a different sampling rate follow this [issue](https://github.com/mozilla/TTS/issues/520).|

<br/>

### Simple packaging - self contained package that runs an HTTP API for a pre-trained TTS model

How to use:

1. Create a fresh virtual environment with Python 3.6
1. `$ apt-get install espeak libsndfile1`
1. `$ pip install python_package_url_from_table_below`
1. `$ python -m TTS.server.server`
1. Open http://localhost:5002

| Model | Dataset | Python package | nginx/uWSGI config files |
| ----- |:-------:|:--------------:|:------------------------:|
|[Tacotron 2 + Forward Attention + PWGAN](https://github.com/mozilla/TTS/issues/345) | LJSpeech | [TTS-0.0.1+92aea2a-py3-none-any.whl](https://github.com/reuben/TTS/releases/download/ljspeech-fwd-attn-pwgan/TTS-0.0.1+92aea2a-py3-none-any.whl) | [tts-nginx-uwsgi.zip](https://github.com/reuben/TTS/releases/download/ljspeech-fwd-attn-pwgan/tts-nginx-uwsgi.zip)|

The server is a Flask application. For deployment with multiple workers see the nginx/uWSGI config files also linked in the table above. Pass `--use_cuda 1` to use GPUs when available.

<br/>

## German
Soon...

<br/>

## Portuguese
[model details](https://github.com/mozilla/TTS/issues/160) by @Edresson