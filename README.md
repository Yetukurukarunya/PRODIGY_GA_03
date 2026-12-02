# PRODIGY_GA_03 – Text Generation with Markov Chains

## Overview
This project was completed as part of the **Generative AI Internship at Prodigy Infotech**.

The objective was to build a text-generation model using Markov Chains. The model learns word-transition patterns from a text corpus and generates new text by probabilistically selecting the next word based on the previous words.

## Dataset
The project uses the **Tiny Shakespeare** text corpus.

Dataset source: [Tiny Shakespeare – GitHub](https://github.com/karpathy/char-rnn/tree/master/data/tinyshakespeare)

The text was cleaned, normalized, and tokenized before training the Markov Chain models.

## Features
- Text preprocessing and tokenization
- First-order Markov Chain implementation
- Second-order Markov Chain implementation
- Word-transition probability calculation
- Probabilistic text generation
- Comparison of first-order and second-order models
- Punctuation-aware text generation
- Interactive text generation interface using Gradio
- Sample generated outputs saved in `generated_samples.txt`

## Technologies Used
- Python
- Google Colab
- Markov Chains
- Regular Expressions
- Collections and Random modules
- Gradio

## How It Works
1. The text corpus is cleaned and tokenized.
2. The model builds word-transition patterns from the text.
3. A first-order model predicts the next word using one previous word.
4. A second-order model uses two previous words to generate text with more local context.
5. The next word is selected based on the learned transition probabilities.
6. The process continues until the requested length is reached or a sentence-ending punctuation mark is generated.

## Project Files
- `PRODIGY_GA_03_Markov_Chain_Text_Generation.ipynb` – Complete implementation and experiments
- `generated_samples.txt` – Example generated text outputs
- `README.md` – Project documentation

## How to Run
1. Open the notebook in Google Colab.
2. Run the notebook cells in order.
3. Allow the dataset to load and the Markov Chain models to be built.
4. Test the text-generation functions with different starting word pairs.
5. Run the Gradio interface cell to interact with the generator.

The Gradio sharing link created during a Colab session is temporary and may expire after the session ends.

## Learning Outcomes
Through this project, I learned how Markov Chains model sequential data, how transition probabilities influence text generation, and how increasing the context size affects generated text.

I also explored text preprocessing, punctuation handling, probabilistic sampling, and building a simple interactive interface.

## Limitations
Markov Chains learn local statistical patterns rather than understanding meaning or grammar. Therefore, generated text may contain repetitive, incomplete, or inconsistent sentences, especially when the available context is limited.

## Internship
**Generative AI Internship – Prodigy Infotech**  
Task 03: Text Generation with Markov Chains
