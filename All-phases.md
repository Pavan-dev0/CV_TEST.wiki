### Phase 1 — Finish preprocessing and hand over the data

**Owner:** your friend doing preprocessing

Have them write down what they changed and hand over:

- The chosen, canonical dataset location. There are copies under `data/` and `MCA_Assignment_Evaluation_Dataset/`; choose one so everyone uses the same files.
- Confirmed columns and data types for all CSVs.
- A record of any missing or invalid image paths, question IDs, or rubric entries.
- A small summary of the dataset: 8 questions, 24 answer images, and 5 rubric points per question.
- Confirmation that `student_answers.csv` is reserved for validation. The live app must score text extracted from the uploaded image.

**Checkpoint:** everyone can load the same cleaned data from the same paths, and the preprocessing owner explains any assumptions or corrections.

### Phase 2 — Agree on the module interfaces

**This is the next thing to do, while preprocessing finishes.** Agree on the handoffs before teammates build modules separately. For example:

- **OCR module:** image in → raw OCR text, student ID, question ID, extracted answer, confidence or review flag out.
- **Data loader:** question ID in → question, reference answer, maximum marks, and rubric concepts out.
- **Evaluator:** answer and rubric concepts in → concept decisions, evidence phrases, model confidence, and preliminary marks out.
- **Feedback module:** covered and missing concepts in → feedback text out.
- **App:** joins those results into an editable evaluation report.

Write these interfaces down in the README or a short design note. Also decide which function signatures and result fields each module will use.

**Checkpoint:** every teammate can describe what their module receives and returns.

### Phase 3 — Build the data loader and OCR in parallel

#### Data loader

Implement src/data\_loader.py:

- Load `questions.csv` and `marking_rubric.csv`.
- Match an ID such as `Q1` to its question and rubric.
- Check that required columns exist and that each rubric’s marks add up to the question’s maximum.
- Resolve image paths consistently from the selected dataset location.

#### OCR and field extraction

Implement src/ocr\_extractor.py:

- Run OCR on the uploaded image and keep the raw text.
- Extract the student ID, question ID, and answer from labels such as “Student ID”, “Question 1”, and “Student Answer”.
- Parse the **answer** separately so question text does not count as the student’s response.
- Flag missing or unclear fields and let the faculty member correct the extracted text.

For your quality-first OCR option, try **PaddleOCR PP-OCRv6 medium**. The documentation describes it as the highest-accuracy tier in its current OCR pipeline. Check the actual results on your 24 images; published OCR benchmarks aren’t measurements on this dataset. ([[PaddleOCR options](https://www.paddleocr.ai/latest/en/version3.x/pipeline_usage/OCR.html)](<https://www.paddleocr.ai/latest/en/version3.x/pipeline_usage/OCR.html>))

**Checkpoint:** an image can be processed without the app reading the question itself as part of the answer, and the data loader finds the correct question and rubric.

### Phase 4 — Add the pretrained concept evaluator

Implement the concept-checking part of src/evaluator.py.

For the quality-first language model, use [**`[MoritzLaurer/DeBERTa-v3-large-mnli-fever-anli-ling-wanli](https://huggingface.co/MoritzLaurer/DeBERTa-v3-large-mnli-fever-anli-ling-wanli)`**](<https://huggingface.co/MoritzLaurer/DeBERTa-v3-large-mnli-fever-anli-ling-wanli>). It is a large, pretrained model for natural-language inference: comparing a premise with a claim to estimate whether the premise supports, contradicts, or is neutral toward the claim. Its model card reports training on several NLI datasets and results on general NLI benchmarks; it does **not** claim to be trained for student grading.

For each rubric concept:

1. Split the student answer into sentences.
2. Compare each sentence—the **premise**—with a clear sentence expressing the rubric concept—the **hypothesis**.
3. Use the model result as evidence for a covered, missing, or needs-review decision.
4. Save the answer sentence that supports the decision so the report can explain it.

Do not turn a similarity or model confidence into marks by itself. The rubric defines the available marks; the model helps find evidence for awarding them. The model weights are large, so load the model once and cache it locally, rather than reloading it each time Streamlit reruns.

**Checkpoint:** for each rubric concept, the evaluator returns a decision and supporting answer phrase. Borderline cases are flagged for faculty review.

### Phase 5 — Calculate preliminary marks and generate feedback

Complete src/evaluator.py and src/feedback\_generator.py:

- Award each rubric point according to its configured mark value when the evidence meets your chosen decision rule.
- Keep the total at or below the question’s maximum marks.
- Return marks as **preliminary**.
- Generate feedback from the covered and missing concepts.
- Preserve the evidence phrases and model decisions in the report.

**Checkpoint:** a sample answer produces a concept-by-concept result, a total, and feedback that agrees with those results.

### Phase 6 — Build the Streamlit app

Implement app.py:

1. Upload and display an image.
2. Show the OCR text and allow the faculty member to edit it.
3. Show the identified student and question, plus the matched reference answer and rubric.
4. Show concept decisions, evidence phrases, missing concepts, and preliminary marks.
5. Allow faculty to override marks.
6. Offer an evaluation report and a way to evaluate another image.

**Checkpoint:** the full image-to-report flow works for one uploaded image, including correction of an OCR mistake.

### Phase 7 — Validate the full pipeline

Use tests/validate\_pipeline.py to run the 24 images through the app’s pipeline. Use `student_answers.csv` only here, as validation data.

Record at least:

- How often OCR gets the student ID and question ID right.
- OCR answer errors compared with the validation answer text.
- The difference between preliminary marks and the illustrative expected marks.
- Cases where the model misses a synonym, misreads a negation, or gives weak evidence.

The dataset has only 24 examples, so use it to find issues and compare approaches—not to claim the model is universally accurate or to overfit thresholds to every expected score. Have a person review some concept-level decisions too: expected total marks alone don’t tell you which individual concepts were correctly identified.

**Checkpoint:** you have a short validation summary and a list of known limitations.

### Phase 8 — Document, demo, and release

Fill in README.md with setup steps, how to run the app, the model names, validation results, and limitations. Prepare a demo with a clean successful image, an OCR correction, a missing concept, and a faculty mark override.

Keep the Git workflow simple: use a short branch per task, merge completed pieces into `main`, and make sure the model cache and virtual environment stay out of Git. Add the dataset images only if course rules allow it and the team wants the repo to include them.

## Suggested ownership for three people

- **Preprocessing owner:** finish Phase 1; then help with validation and results.
- **OCR owner:** build OCR and field extraction in Phase 3.
- **You / integration owner:** coordinate Phase 2, data loading, evaluator interfaces, Streamlit integration, and the final demo. The evaluator can be a shared task if the OCR owner finishes early.

The immediate next step is **Phase 2: write down the module interfaces and choose the one canonical dataset path**. That lets OCR and data-loading work proceed in parallel while preprocessing is wrapped up