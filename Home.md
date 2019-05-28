<p align="center"><img src="https://user-images.githubusercontent.com/1402048/52643646-c2102980-2edd-11e9-8c37-b72f3c89a640.png" data-canonical-src="![TTS banner](https://user-images.githubusercontent.com/1402048/52643646-c2102980-2edd-11e9-8c37-b72f3c89a640.png =250x250)
" width="320" height="95" /></p>

TTS is a deep learning based text2speech solution. It favors simplicity over complex and large models and yet, it aims to achieve state of the art results.

Currently, we propose two model architectures, plotted on [Tacotron](https://arxiv.org/abs/1703.10135) and [Tacotron2](https://arxiv.org/abs/1712.05884). There are many improvements over the initial architectures espeically for the attention module.

Tacotron based model is smaller and targets faster training/inference whereas Tacotron2 based model is almost 3 times larger but achieves better results by using a neural vocoder (WaveRNN, WaveNet etc.). Be mindful to choose the right architecture serving your needs. 

So far, based on our experiments, TTS is able to give on par or better performance compared to other open-sourced text2speech solutions. It also supports various languages (English, German, Chinese etc.), with very little change.  

Tacotron model:

(thanks to @[yweweler](/yweweler))
![](https://user-images.githubusercontent.com/10332831/50150681-f8a33c80-02be-11e9-93eb-b894209ceed7.png)

Tacotron2 model (from the paper):


![](https://cdn-images-1.medium.com/max/800/1*fOfgv91uW0osDqddnJjdww.jpeg)



