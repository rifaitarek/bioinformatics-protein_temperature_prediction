# Protein Temperature Prediction Tool

The **Protein Temperature Prediction Tool** is a Streamlit-based web application that predicts the optimal functional temperature of proteins based on their amino acid FASTA sequences. Using machine learning models trained on diverse protein sequences, the tool processes user-provided FASTA files or manually entered sequences, generates biochemical features, applies dimensionality reduction (PCA), predicts temperatures, and visualizes results in a color-coded bar chart. Predictions can be downloaded as a CSV file for further analysis. You can check the app here: [https://protein-temp-prediction.streamlit.app/](https://protein-temp-prediction.streamlit.app/)

## Features
- **Flexible Input**: Upload FASTA files (`.fasta`, `.fa`, `.faa`) or paste sequences in FASTA format.
- **Feature Extraction**: Generates biochemical and structural features from amino acid sequences.
- **PCA Transformation**: Reduces feature dimensionality for efficient prediction.
- **Temperature Prediction**: Uses a trained machine learning model to estimate optimal functional temperatures.
- **Interactive Visualization**: Displays predictions in a color-coded bar chart.
- **Exportable Results**: Download predictions as a CSV file.

## How It Works
1. **Input Sequence(s)**: Upload a FASTA file or paste a sequence in FASTA format (e.g., `>ID` followed by the sequence).
2. **Feature Generation**: Converts FASTA input to CSV and extracts relevant features.
3. **PCA Transformation**: Applies Principal Component Analysis to reduce feature complexity.
4. **Temperature Prediction**: Predicts optimal functional temperatures using a machine learning model.
5. **Visualization & Export**: Displays results in a bar chart and allows downloading predictions as a CSV file.

## Example Input
Below is a sample FASTA sequence for testing:

```plaintext
>CAA47387.1 collagen [Mus musculus]
MAVPPGPLQLLGILFIISLNSVRLIQAGAYYGIKPLPPQIPPQIPPQIPQYQPLGQQVPHMPLGKDGLSM
GKEMPHMQYGKEYPYLPQYMKEIPPVPRMGKEVVPKKGKEVPLASLRGEQGPRGEPGPRGPPGPPGLPGH
GMPGIKGKPGPQGYPGIGKPGMPGMPGKPGAMGMPGAKGEIGPKGEIGPMGIPGPQGPPGPHGLPGIGKP
GGPGLPGQPGAKGERGPKGPPGPPGLQGPKGEKGFGMLGLPGLKGPPGMHGPPGPVGLPGVGKPGVTGFP
GPQGPLGKPGPPGEPGPQGLIGVPGVQGPPGMPGVGKPGQDGSRGQPGFPGGKGEQGLPGLPGPPGLPGV
GKPGFPGPKGHRGIGGVPGVLGPRGEKGPIGAPGMGGPPGEPGLPGIPGPMGPPGAIGFPGPKGEGGVVG
PQGPPGPKGEPGLQGFPGKPGFLGEVGPPGMRGLPGPIGPKGEGGHKGLPGLPGVPGLLGPKGEPGIPGD
QGLQGPPGIPGIVGPSGPIGPPGIPGPKGEPGLPGPPGFPGVGKPGVAGLHGPPGKPGALGPQGQPGLPG
PPGPPGPPGPPAVMPTPSPQGEYLPDMGLGIDGVKTPHAYAGKKGKHGGPAYEMPAFTAELTVPFPPVGA
PVKFDKLLYNGRQNYNPQTGIFTCEVPGVYYFAYHVHCKGGNVWVALFKNNEPMMYTYDEYKKGFLDQAS
GSAVLLLRPGDQVFLQNPFEQAAGLYAGQYVHSSFSGYLLYPM
```
