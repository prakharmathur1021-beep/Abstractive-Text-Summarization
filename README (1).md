# Abstractive Text Summarization of Research Papers

This project demonstrates how to perform **abstractive summarization** of research papers using Hugging Face's Transformers (PEGASUS / LED models).  
The pipeline extracts text from PDF research papers, preprocesses it, and generates concise summaries.

---

## 📌 Features
- Upload and extract text from PDF research papers (`pdfplumber`).
- Clean and preprocess raw text (`clean-text`).
- Tokenize text using Hugging Face tokenizers.
- Load a pre-trained abstractive summarization model (`pszemraj/led-large-book-summary`).
- Generate summaries using beam search and other decoding parameters.
- Split long documents into manageable token batches for summarization.
- Select the best summary based on generation scores.

---

## 🛠️ Requirements

The project requires the following dependencies:

- Python 3.8+
- [transformers](https://huggingface.co/transformers/)
- [torch](https://pytorch.org/)
- [pdfplumber](https://github.com/jsvine/pdfplumber)
- [clean-text](https://pypi.org/project/clean-text/)
- [tqdm](https://github.com/tqdm/tqdm)
- sentencepiece
- pymupdf

Install dependencies:

```bash
pip install transformers pdfplumber torch clean-text[gpl] tqdm sentencepiece pymupdf
```

---

## 🚀 Usage

1. **Upload PDF**  
   Upload your research paper (PDF) in Google Colab or your local environment.

2. **Extract Raw Text**  
   Extract text using `pdfplumber`.

3. **Load Pre-trained Model**  
   The project uses `pszemraj/led-large-book-summary`:

   ```python
   from transformers import AutoTokenizer, AutoModelForSeq2SeqLM
   model_name = "pszemraj/led-large-book-summary"
   model = AutoModelForSeq2SeqLM.from_pretrained(model_name).to("cuda")
   tokenizer = AutoTokenizer.from_pretrained(model_name)
   ```

4. **Summarization Pipeline**  
   - Preprocess and tokenize text.
   - Generate summaries with beam search and other parameters.
   - Split long text into token batches if necessary.
   - Collect and score summaries.

5. **Select Best Summary**  
   Summaries are scored, and the best one is selected and displayed.

---

## 📂 Project Structure

```
abstractive_text_summarization.ipynb   # Main notebook
README.md                              # Documentation (this file)
```

---

## 📊 Example Output

After running the notebook, the output will look like:

```
Best Summary: [Generated summary text here...]
Score:  -0.1234
```

---

## 🔮 Future Improvements
- Add ROUGE / BLEU evaluation against reference summaries.
- Fine-tune PEGASUS or LED models on domain-specific datasets (e.g., arXiv papers).
- Support hierarchical summarization for very long documents.

---

## 🙌 Acknowledgements
- Hugging Face Transformers library.
- `pdfplumber` for PDF text extraction.
- `clean-text` for preprocessing.
- Research summarization model: [pszemraj/led-large-book-summary](https://huggingface.co/pszemraj/led-large-book-summary).
