# StudySmart AI

CS 450 | Team 6 | Fall 2026

## About the Project

StudySmart AI is a study tool that lets students upload course materials and generate explanations, summaries, and practice questions at different difficulty levels.

It uses retrieval-augmented generation (RAG) to find relevant information in the uploaded materials before generating a response. It also displays the source passages so students can check the answers.

## Models and Tools

- Python and Google Colab
- Flan-T5-base for text generation
- Sentence-BERT (all-MiniLM-L6-v2) for embeddings
- FAISS for retrieving relevant passages
- SciQ for model evaluation
- Gradio for the user interface

We use pretrained models without additional training or fine-tuning.

## How to Run

1. Download `StudySmart_Phase4_Complete.ipynb` from this repository.
2. Open the notebook in [Google Colab](https://colab.research.google.com/).
3. Go to Runtime > Change runtime type and select a T4 GPU and Python 3.12 (runtime version 2026.07).
4. Install the dependencies in Section 1. If you encounter dependency conflicts, use the following installation command instead:

```python
%pip install "transformers==4.57.6" "sentence-transformers==5.6.0" "datasets==4.0.0" "faiss-cpu==1.16.1" "huggingface-hub>=0.34.0,<1.0" pdfplumber python-pptx "rouge-score==0.1.2" "bert-score==0.3.13" "gradio==5.49.1" sentencepiece
```

5. Restart the session if needed and run Sections 2–7 in order. These sections load the models, run the experiments, and generate the results and graphs.
6. Run Section 10 to download the results as a ZIP file.

The models and datasets are downloaded automatically. No API key is required.

## Testing Course Materials

Run Section 8 to test StudySmart using a PDF, PPTX, or TXT file.

Upload a file and enter a topic covered in the material. The notebook generates 27 study outputs across the three systems and creates two CSV files for human evaluation.

Section 9 is only needed if both reviewers have completed their evaluation files.

## Using the Interface

1. Run Sections 2 and 3 to load the models and functions.
2. Run the first part of Section 8 and the cell containing `K = 3`.
3. Run Section 11 to launch the Gradio interface.
4. Upload your course material.
5. Enter a topic and select a study task and difficulty level.
6. Click Generate.

You do not need to rerun the SciQ experiments to use the interface. Avoid upgrading Gradio separately, as this may cause dependency conflicts. Use files containing extractable text and avoid uploading private materials through public sharing links.

## Evaluation

We compared three systems using the same 60 SciQ test questions with available supporting passages:

- **Base 0:** Flan-T5 without retrieval.
- **Base 1:** Extractive baseline using retrieved passages.
- **RAG:** Flan-T5 with retrieved passages.

A random seed of 450 was used for reproducibility. We used 40 validation questions to select the retrieval setting. The SciQ experiment used k = 4, while course material testing used k = 3.

## Results

| Metric | Base 0 | Base 1 | RAG |
| --- | ---: | ---: | ---: |
| Groundedness | 6.7% | 26.7% | 10.0% |
| ROUGE-L | 0.156 | 0.136 | 0.601 |
| BERTScore F1 | 0.845 | 0.790 | 0.875 |
| Exact-match accuracy | 6.7% | 0.0% | 50.0% |

RAG performed better in answer accuracy, ROUGE-L, and BERTScore. However, the extractive baseline had the highest groundedness score.

The low groundedness scores may be related to the limitations of the NLI model when evaluating short answers.

The notebook includes the experimental results, confidence intervals, graphs, and statistical comparisons.

## Limitations

- The evaluation was limited to 60 SciQ test questions.
- Generated responses may still contain incorrect or unsupported information.
- Document extraction may not work well with scanned PDFs or image-based content.
- Human evaluation forms were generated, but human ratings have not been completed.
- Performance depends on the quality of the uploaded course materials.
