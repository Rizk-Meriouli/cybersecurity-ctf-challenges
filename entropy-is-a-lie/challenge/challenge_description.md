## Challenge Description

You are given a list of previously generated CAPTCHA tokens.

Each token follows a consistent format, but the system claims the values are generated using secure randomness.

Your mission is to determine whether that claim is true.

---

## Objective
Predict the **next valid token** that the system will generate.

---

## Constraints
- Python only
- No external services
- No direct access to the generator
- Analysis must be reproducible

---

## Submission
Submit:
- Your prediction
- Your Python script
- A short explanation of the weakness

---

```bash
python validator/validate.py YOUR_PREDICTED_TOKEN

If your prediction is correct, the validator will confirm success.
