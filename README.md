# ESPnet3: Democratizing Speech Technology in the Foundation Model Era

Tutorial at the 2026 IEEE Spoken Language Technology Workshop (SLT 2026). Official tutorial page: https://attend.ieee.org/slt-2026/tutorials/

Presenters:

- Shinji Watanabe (Carnegie Mellon University)
- Masao Someki (Carnegie Mellon University)
- Jinchuan Tian (Carnegie Mellon University)
- Samuele Cornell (Carnegie Mellon University)
- Yu Tsao (Academia Sinica; Chung Yuan Christian University)
- Eric Bezzam (Hugging Face)

This tutorial is a practical introduction to ESPnet3 for speech research with foundation models. It covers data organization, fine-tuning and adaptation, speech enhancement without clean speech, speech quality assessment, evaluation, and the ESPnet3 support for ATLAS (Agentic ASR Tuning for Research Labor Scaling), a framework for agent-assisted experimentation in automatic speech recognition (ASR). The sessions combine slides with hands-on notebooks that run on Google Colab.

## Program

| # | Session | Presenter | Duration |
| --- | --- | --- | --- |
| 1 | Speech Research in the Foundation Model Era | Shinji Watanabe | 10 min |
| 2 | Data and Experiment Design in ESPnet3 | Masao Someki | 20 min |
| 3 | Efficient Fine-tuning and Adaptation | Masao Someki, Jinchuan Tian | 25 min |
|  | Q&A and break |  | 5 min |
| 4 | Efficient Fine-tuning and Adaptation II | Samuele Cornell | 15 min |
| 5 | Speech Quality and Intelligibility (hands-on) | Yu Tsao | 20 min |
| 6 | Evaluation of Modern Speech Systems | Eric Bezzam | 20 min |
| 7 | Open Problems and Discussion | Shinji Watanabe | 5 min |

Main slide deck: [ESPnet3Tutorial-SLT2026_Slides.pdf](ESPnet3Tutorial-SLT2026_Slides.pdf) ([Google Slides](https://docs.google.com/presentation/d/1M0GXZk6JW2AAtIx-fsWNOz8cXXsv10kLv22Q-Rpke7k)). The slides and notebooks are also stored in this repository. The notebooks open in Google Colab. To run a notebook, select "File > Save a copy in Drive".

### 1. Speech Research in the Foundation Model Era (Shinji Watanabe, 10 min)

We discuss how foundation models are changing speech research and why speech-specific frameworks remain important. We then introduce ESPnet3 and its major differences from ESPnet2.

Slides: [ESPnet3Tutorial-SLT2026_Part1_Slides.ipynb](ESPnet3Tutorial-SLT2026_Part1_Slides.ipynb) ([open in Colab](https://colab.research.google.com/github/espnet/ESPnet3Tutorial-SLT2026/blob/main/ESPnet3Tutorial-SLT2026_Part1_Slides.ipynb))

### 2. Data and Experiment Design in ESPnet3 (Masao Someki, 20 min)

We introduce the data organization of ESPnet3, dataset sharding, scalable I/O with OmniIO, and recipe design, together with a lightweight hands-on example.

Slides: [ESPnet3Tutorial-SLT2026_Part2_Data.pptx](ESPnet3Tutorial-SLT2026_Part2_Data.pptx) ([Google Drive](https://docs.google.com/presentation/d/1Z7o7dIR8nP19NmSHePVB7sKax0alIht8))

Notebook: [ESPnet3Tutorial-SLT2026_Bagpiper_HF_Jobs.ipynb](ESPnet3Tutorial-SLT2026_Bagpiper_HF_Jobs.ipynb) ([open in Colab](https://colab.research.google.com/drive/1orfgucSgO7_WmieqTYRN62bD1EpvShaY))

### 3. Efficient Fine-tuning and Adaptation (Masao Someki and Jinchuan Tian, 25 min)

We cover practical fine-tuning of large-scale speech models and speech foundation models, including Bagpiper. We also introduce the native ESPnet3 support for ATLAS (Agentic ASR Tuning for Research Labor Scaling) for agent-assisted experimental iteration.

Slides: [ESPnet3Tutorial-SLT2026_Part3_Efficiency.pptx](ESPnet3Tutorial-SLT2026_Part3_Efficiency.pptx) ([Google Drive](https://docs.google.com/presentation/d/1hNudS0Aw43L37zBgRIhUPP8WW8DhSl2g))

Notebook: [ESPnet3Tutorial-SLT2026_Bagpiper_HF_Jobs.ipynb](ESPnet3Tutorial-SLT2026_Bagpiper_HF_Jobs.ipynb) ([open in Colab](https://colab.research.google.com/drive/1orfgucSgO7_WmieqTYRN62bD1EpvShaY))

### Q&A and Break (5 min)

### 4. Efficient Fine-tuning and Adaptation II (Samuele Cornell, 15 min)

We cover self-training and adaptation for speech enhancement without clean speech, using the SNOAR (Self-training with Noise filtering, Observation adding, and Remixing) framework.

Notebook: [ESPnet3Tutorial-SLT2026_SNOAR_Adaptation.ipynb](ESPnet3Tutorial-SLT2026_SNOAR_Adaptation.ipynb) ([open in Colab](https://colab.research.google.com/drive/1qOqQnQUt29Dm8p-mCRbf9lauqGTs8pnY))

### 5. Speech Quality and Intelligibility, hands-on (Yu Tsao, 20 min)

We go from traditional metrics (e.g., the Perceptual Evaluation of Speech Quality, PESQ) to recent advances in quality prediction. We discuss the reliability of metrics and why no single metric captures all aspects of speech quality. The session uses VERSA (Versatile Evaluation of Speech and Audio) and a new model for quality prediction.

Notebook: [ESPnet3Tutorial-SLT2026_Speech_Quality.ipynb](ESPnet3Tutorial-SLT2026_Speech_Quality.ipynb) ([open in Colab](https://colab.research.google.com/drive/1VQcxghko7F2Pgu85MVMSKDj6Z43vpXnb))

### 6. Evaluation of Modern Speech Systems (Eric Bezzam, 20 min)

We discuss reproducible and multi-dimensional evaluation, including the limitations of relying on a single metric.

Notebook: [ESPnet3Tutorial-SLT2026_Evaluation_of_Modern_Speech_Systems.ipynb](ESPnet3Tutorial-SLT2026_Evaluation_of_Modern_Speech_Systems.ipynb) ([open in Colab](https://colab.research.google.com/drive/1-mIG-yjyMuJQfaBXQVXTXfv3t0dQLDYa))

### 7. Open Problems and Discussion (Shinji Watanabe, 5 min)

We conclude with open challenges and future directions for ESPnet3 and for community-driven speech research infrastructure.

## Resources

- ESPnet: https://github.com/espnet/espnet
- ESPnet3 paper (Interspeech 2026): [ISCA Archive](https://www.isca-archive.org/interspeech_2026/someki26_interspeech.html) · [arXiv](https://arxiv.org/abs/2606.21854)
