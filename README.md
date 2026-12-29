# Introduction to Deep Learning & Generative AI

**IIT Madras BS · Independent student study guide**

<!-- Once the site is live, add its GitHub Pages URL here and in the repository's About section. -->

Study all 12 weeks, check a formula or practise a complete past paper. Each week starts with a checklist and a revision sheet, then walks through the concepts, calculations and PyTorch examples before you attempt the questions.

**[Download the notes](#pdf-bundles)** · **[Find a topic](#weekly-index)** · **[Use the website](#interactive-study-desk)** · **[Run locally](#run-locally)**

## PDF bundles

Each PDF opens with a clickable contents page. In the question bank, select **Solution** to see the working. Select **Question** to return to the original problem.

| Download | Main topics | Pages | Past questions |
| --- | --- | ---: | ---: |
| [Weeks 01–04](./DL-GenAI-Weeks-01-04.pdf) | PyTorch, neural networks, backpropagation and computer vision | 158 | 115 |
| [Weeks 05–08](./DL-GenAI-Weeks-05-08.pdf) | Optimization, GANs, recurrent networks and translation | 120 | 76 |
| [Weeks 09–12](./DL-GenAI-Weeks-09-12.pdf) | Attention, transformers, diffusion, RAG and fine-tuning | 132 | 52 |
| **Total** | **12 weeks** | **410** | **243** |

## Weekly index

Page numbers refer to the PDF for that four-week bundle. The **Solutions** column takes you past the answer key to the worked explanations.

| Week | Topics | Notes | PYQs | Solutions |
| ---: | --- | ---: | ---: | ---: |
| 01 | Tensors, broadcasting, linear regression and perceptrons | 2 | 21 | 39 |
| 02 | Activations, loss functions, backpropagation and regularization | 44 | 65 | 91 |
| 03 | Convolution, pooling, receptive fields and parameter counts | 99 | 113 | 128 |
| 04 | CNN architectures, transfer learning, U-Net and segmentation | 134 | 145 | 155 |
| 05 | Convexity, gradient descent, momentum, Adam and scheduling | 2 | 13 | 27 |
| 06 | Latent variables, GAN training, mode collapse and VAEs | 31 | 43 | 54 |
| 07 | Language models, perplexity, RNNs and backpropagation through time | 58 | 69 | 80 |
| 08 | LSTM, GRU, encoder–decoder models, beam search and BLEU | 85 | 105 | 117 |
| 09 | Embeddings, self-attention, cross-attention and masking | 2 | 24 | 34 |
| 10 | Transformer blocks, positional encoding, LayerNorm and computation costs | 37 | 55 | 65 |
| 11 | Vision transformers, FID, Inception Score, CLIP and diffusion | 68 | 90 | 96 |
| 12 | Tokenization, GPT, retrieval-augmented generation, LoRA and fine-tuning | 99 | 122 | 130 |

## Interactive study desk

The website includes **11 past papers**, **12 graded assignments**, **2 practice assignments** and **87 external resources**. You can work through a topic across papers or practise one paper in its original order.

- Press **/** to search for a concept, formula, resource or question number.
- Open **Practice** to experiment with one calculator per week. Change an input and predict the result before checking it.
- Filter **PYQs** by paper, question type or progress. Select a question image to zoom in on code or diagrams.
- Choose **Show solution** after making an attempt. Mark the question **Mastered** or **Try again**.
- Open **Review** to revisit your saved questions. Checklist progress, question status and theme stay in the current browser. Clearing site data removes them.

### A 45-minute revision session

| Time | Task |
| --- | --- |
| 5 minutes | Pick a week and write its main formulas from memory. |
| 15 minutes | Work through one derivation. Change a number and solve it again. |
| 20 minutes | Attempt three to five past questions with the solutions hidden. |
| 5 minutes | Compare your working with the solutions. Save any question you guessed or could not explain. |

**For a mock exam**, choose **Browse past papers** on the home page, pick an end-term paper and set your own timer. Leave the solutions closed until you finish. Use the marking rules for your exam.

## Run locally

Download the repository using **Code → Download ZIP**, extract it and open `index.html` in a browser. Keep the `assets/` directory and the three PDFs beside it. No build step, account or API key is required.

If you prefer a local server, run this command from the extracted folder with Python 3 installed.

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the local study desk](http://127.0.0.1:8000/). The notes, question images and solutions work offline after download. External readings and videos require internet access.

<details>
<summary><strong>Publish a copy with GitHub Pages</strong></summary>

1. Keep `index.html`, `assets/`, the three PDFs and `.nojekyll` at the repository root. Commit the extracted files together.
2. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the branch containing the files, choose **/ (root)** and save.
4. Open the published URL and check a question image, a solution and a PDF download. Add the live URL to the repository’s **About** section so classmates can find it.

If notes load but images are missing, check that `assets/` was committed with the original filenames and capitalization.

[GitHub Pages publishing guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

</details>

## Sources and answer-key notes

The weekly order follows the [IIT Madras course playlist](https://www.youtube.com/playlist?list=PLZ2ps__7DhBa9hqi20allqocTSUUt3nWX) and accompanying lecture slides. The main theoretical reference is [*Deep Learning* by Goodfellow, Bengio and Courville](https://www.deeplearningbook.org/). Each week also links to selected videos, tutorials and further reading.

Past questions and supplied keys come from BTechi paper copies. The worked solutions are independent explanations. Where a key depends on an assumption or conflicts with the calculation, the guide flags the discrepancy. In Weeks 3–7, **51 practice prompts** were reconstructed from assignment explanations where the original wording or code was incomplete.

This is a student-created resource, independent of IIT Madras. Original slides, questions and assignment material belong to their respective owners. Check redistribution permissions before publishing third-party material.

## Found a mistake?

Please open an issue with the **week**, **PDF page or website section**, **paper date and question number** where relevant, and your proposed correction. For numerical questions, include the formula and intermediate steps so others can reproduce the result.
