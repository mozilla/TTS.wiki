<p align="center"><img src="https://user-images.githubusercontent.com/1402048/104139991-3fd15e00-53af-11eb-8640-3a78a64641dd.png" data-canonical-src="![TTS banner](https://user-images.githubusercontent.com/1402048/104139991-3fd15e00-53af-11eb-8640-3a78a64641dd.png =250x250)
" width="256" height="256" /></p>

TTS is a deep learning based text2speech solution. It favors simplicity over complex and large models and yet, it aims to achieve the state of the art results.

Based on [user study](https://ttschoice.github.io/), TTS is able to give on par or better performance compared to other commercial and open-source text2speech solutions. It also supports various languages and already applied to more than 13 different languages by our community. 

TTS system we use comprises two separate deep neural networks. The first network computes acoustic features from given text input. The second network produces the voice from the computed acoustic features. We call the first model as "text2feat" and the second "vocoder".

Currently, we propose two text2feat model architectures, plotted on [Tacotron](https://arxiv.org/abs/1703.10135) and [Tacotron2](https://arxiv.org/abs/1712.05884). We also introduce many other advanced techniques to the original models to improve the overall model performance. Some of the techniques are;

* [Gradual Training.](https://erogol.com/gradual-training-with-tacotron-for-faster-convergence/)
* [Double Decoder Consistency.](https://erogol.com/solving-attention-problems-of-tts-models-with-double-decoder-consistency/)
* Different Attention Techniques (Graves, Forward, Location Sensitive).
* Multi-Speaker model with Global Style Tokens.

Tacotron based model is smaller and targets faster training/inference whereas Tacotron2 based model is almost 3 times larger but achieves better results by using a neural vocoder (WaveRNN, WaveNet, etc.). Be mindful to choose the right architecture serving your needs. 

We provide different vocoder networks. Currently, we provide [MelGAN](https://arxiv.org/abs/1910.06711), [Multi-Band MelGAN](https://arxiv.org/abs/2005.05106), and [ParallelWaveGAN](https://arxiv.org/abs/1910.11480) models. These models are our choices since they provide much easier training and faster inference compared to their counterparts (WaveNet, WaveRNN, etc.). Combining these vocoders with our text2feat models, you can achieve real-time speech synthesis on both GPU and CPU platforms.

MelGAN and ParallelWaveGAN come with a trade-off between quality and speed. MelGAN is almost 5 times faster than ParallelWaveGAN however, depending on the dataset, ParallelWaveGAN provides better quality. You can pick the right vocoder network model in accordance with your requirements as the text2feat model. To sum up, MultiBand-Melgan with Tacotron provides the fastest run-time and ParallelWaveGAN with Tacotron2 provides the best quality.

<!----
<br/>
<p align="center">
  <img src="https://user-images.githubusercontent.com/10332831/50150681-f8a33c80-02be-11e9-93eb-b894209ceed7.png" height="500" /><br/>
  <em>Tacotron model figure by @yweweler</em>
</p>
<br/>
<p align="center">
  <img src="https://cdn-images-1.medium.com/max/800/1*fOfgv91uW0osDqddnJjdww.jpeg" height="500" /><br/>
  <em>Tacotron2 model figure from the paper.</em>
</p>
--->




