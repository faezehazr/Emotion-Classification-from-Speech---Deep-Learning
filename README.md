This deep learning project focuses on classifying emotions from audio speech signals using the \*\*Berlin Database of Emotional Speech (Emo-DB)\*\*. Various deep learning models including \*\*BiLSTM\*\*, \*\*1D CNN\*\*, and \*\*pretrained Wav2Vec2 + Logistic Regression\*\* were developed and evaluated.



---



\### 📚 Table of Contents



1\. \[Dataset](#dataset)

2\. \[Data Preparation](#data-preparation)

3\. \[Data Augmentation](#data-augmentation)

4\. \[Feature Extraction](#feature-extraction)

5\. \[Models](#models)



&nbsp;  \* BiLSTM

&nbsp;  \* 1D CNN

&nbsp;  \* Wav2Vec2 + Logistic Regression

6\. \[Evaluation](#evaluation)

7\. \[Conclusion](#conclusion)



---



\### 📁 Dataset



\* \*\*Source\*\*: Berlin Emotional Speech Dataset (Emo-DB)

\* \*\*Samples\*\*: 535 labeled speech files

\* \*\*Emotions\*\* (7): Anger, Boredom, Disgust, Fear, Happiness, Sadness, Neutral

\* \*\*Speakers\*\*: 10 professional German actors (5 male, 5 female)

\* \*\*Structure\*\*: 10 fixed German sentences, labeled with filenames like `16a04Ab.wav`



---



\### 🛠️ Data Preparation



\* \*\*MFCC Feature Extraction\*\*: Extracted Mel-Frequency Cepstral Coefficients (MFCCs) to represent time-frequency information of the speech.

\* \*\*Metadata Parsing\*\*: Extracted speaker ID, sentence type, emotion label, duration, etc., using filename conventions.

\* \*\*Feature Selection\*\*: Filtered metadata for relevant fields and built a structured DataFrame.

\* \*\*Visualization\*\*: Displayed emotion distribution and spectrograms to verify data quality.



---



\### 🔁 Data Augmentation



Applied augmentation techniques to balance and enrich the dataset:



\* Pitch shifting

\* Time-stretching

\* Noise injection

\* Result: Improved class balance and feature diversity



---



\### 🎼 Feature Extraction



\* MFCC features extracted from both \*\*original and augmented\*\* samples

\* All features \*\*zero-padded\*\* to fixed length for consistent model input

\* Features \*\*stacked\*\* into a single matrix for training



---



\### 🧠 Models



\#### ✅ BiLSTM



\* Input: MFCC sequences

\* 2 stacked Bidirectional LSTM layers

\* Dense + Dropout layers

\* \*\*Softmax output\*\* for 7-class emotion classification

\* \*\*Optimizer\*\*: Adam | \*\*Loss\*\*: Categorical Crossentropy

\* \*\*EarlyStopping\*\* \& \*\*ModelCheckpoint\*\* used



\#### ✅ 1D CNN



\* Input: MFCCs reshaped to 3D (samples, features, 1)

\* 3 Conv1D layers with BatchNorm, MaxPooling, Dropout

\* Flatten + Dense + Softmax output

\* Feature scaling with `StandardScaler`

\* \*\*Optimizer\*\*: Adam (lr=0.0008)

\* \*\*Training\*\*: EarlyStopping \& ReduceLROnPlateau



\#### ✅ Wav2Vec2 + Logistic Regression



\* Used \*\*pretrained Wav2Vec2\*\* (no fine-tuning) for audio embedding

\* Mean pooled embeddings passed to \*\*Logistic Regression\*\*

\* Faster pipeline but lower accuracy than deep models



---



\### 📊 Evaluation



| Model                   | Accuracy | Notes                                  |

| ----------------------- | -------- | -------------------------------------- |

| BiLSTM                  | \\~84%    | Strong generalization, no overfitting  |

| 1D CNN                  | \\~82%    | Performs well, fast convergence        |

| Wav2Vec2 + LogisticReg. | \\~78%    | Good baseline, best on sadness/neutral |



\* All models evaluated using:



&nbsp; \* \*\*Confusion Matrices\*\*

&nbsp; \* \*\*Classification Reports\*\*

&nbsp; \* \*\*Accuracy/Loss Curves\*\*



---



\### ✅ Conclusion



\* BiLSTM and 1D CNN models outperformed the pretrained baseline.

\* Deep learning models trained directly on MFCCs are more effective for emotion classification.

\* Wav2Vec2 is a fast baseline but may benefit from \*\*fine-tuning\*\*.



---



