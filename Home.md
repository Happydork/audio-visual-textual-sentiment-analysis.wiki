Welcome to the audio-visual-textual-sentiment-analysis wiki!

The one dimension positive/negative sentiment score is limited. Many neuro-scientists have proposed a three dimensional sentiment score based on the core neurotransmitters. [Emotional Matrix wiki](https://en.wikiversity.org/wiki/Motivation_and_emotion/Book/2017/Neurotransmitters_and_emotion)

The core neurotransmitters: 
* Norepinephrine/Noradrenaline – Stress
* Dopamine – Reward
* Serotonin – Punishment

* Fourth: GABA – Inhibition/Intensity? - Doesn't fit into model, but might be useful for Sarcasm & Humor Identification 

If this model is correct, there should exist a trainable model which would be able to identify the levels of these neurotransmitters within the person communicating. 

From film and tv, I should be able to obtain training data including:
* Text
* Tone - [Kaggle Dataset](https://www.kaggle.com/datasets/uwrfkaggler/ravdess-emotional-speech-audio)
* Body Language

That training data should focus on the eight emotional extremes of: (NDS)
* 000 - Shame / Humiliation 
* 001 - Contempt / Disgust
* 010 - Fear / Terror
* 011 - Enjoyment / Terror
* 100 - Distress / Anguish
* 101 - Surprise
* 110 - Rage / Anger
* 111 - Interest / Excitement

To prove the neurotransmitter model one would train a sentiment model on seven of the above states. If the trained sentiment model is able to accurately predict the eighth state, for all combination of seven states, the neurotransmitter model may be considered accurate.

![heim_cube_of_emotion](https://upload.wikimedia.org/wikipedia/commons/6/6e/L%C3%B6vheim_cube_of_emotion.svg)

Other items to classify for:
* Humor
* Sarcasm

Featurization:
* Audio Sample
  * Average pitch
  * STD of pitch
  * Slope of pitch
  * Normalized STD of volume
  * Slope of volume
  * Average speed of words
  * STD of speed of words
  * Slope of speed of words
  * Average length of pauses
  * STD of length of pauses
  * Slope of length of pauses
* Speaker
  * Average pitch
  * STD of pitch
  * Slope of pitch
  * Normalized STD of volume
  * Slope of volume
  * Average speed of words
  * STD of speed of words
  * Slope of speed of words
  * Average length of pauses
  * STD of length of pauses
  * Slope of length of pauses

Data:
I was thinking of training a model off of (good) actors speech as it should be the cleanest signal 
* Pull the audio from YouTube clips 
* Pull closed caption info info from clips
* Text to speech from audio
* Run CC against a transformer to check for accurate CC representation
* Run text2speech against a transformer to check for accurate CC representation
* Clean or toss error laden data  

