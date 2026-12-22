# Travel Reimbursement Approval Agent

An AI-assisted travel reimbursement review system built for the GenAI Developer candidate assignment. The project evaluates employee travel claims against a defined reimbursement policy, identifies missing documentation, calculates eligible amounts, and recommends an approval decision. Claims that exceed policy limits, lack required evidence, or require additional judgement are routed for manual review.

> **Assignment submission note:** The assignment specifies that the single Jupyter notebook is the primary and only deliverable, and that setup instructions, required environment variables, demo instructions, and key design choices should be included in the notebook itself. This README is supplementary repository documentation; it does not replace the notebook's required sections.

## 1. Project objectives

The agent is designed to:

- Accept and inspect travel reimbursement claim information.
- Apply policy rules to expense categories, limits, receipts, submission dates, and approval thresholds.
- Use dedicated tools/functions for policy lookup and claim evaluation/calculation.
- Produce a structured decision for each claim.
- Explain the decision and identify missing documents or policy references.
- Escalate uncertain, exceptional, or policy-sensitive cases to a human reviewer.

The system is a decision-support workflow. It does not replace an authorised finance or management approval process.

## 2. Repository contents

The repository should contain the assignment notebook and any files genuinely required to run it. For example:

```text
Travel-Reimbursement-Approval-Agent/
├── AbhiudayaPratapSingh.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

Adjust the notebook filename above if the file in the repository has a different name. Do not commit API keys, `.env` files containing secrets, virtual environments, or generated cache files.

## 3. Requirements

- Python 3.10 or a compatible version supported by the packages in `requirements.txt`
- Jupyter Notebook or JupyterLab
- Packages listed in `requirements.txt`
- A Gemini API key only if the notebook's live Gemini execution path is being used

Use the notebook and `requirements.txt` as the source of truth for the exact package versions and configuration used by this project.

## 4. Setup

### Clone the repository

```bash
git clone https://github.com/Abhi2005-abhi/Travel-Reimbursement-Approval-Agent.git
cd Travel-Reimbursement-Approval-Agent
```

### Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If the repository does not contain a `requirements.txt`, install the dependencies documented in the notebook instead. Do not invent or install additional packages that the notebook does not use.

## 5. Environment configuration

If you are running the notebook's Gemini-powered path, provide your own API key through an environment variable named:

```text
GEMINI_API_KEY
```

Do not paste the key into a notebook cell, source file, README, or Git commit.

**Windows PowerShell (current terminal session):**

```powershell
$env:GEMINI_API_KEY="your_api_key_here"
```

**macOS / Linux (current terminal session):**

```bash
export GEMINI_API_KEY="your_api_key_here"
```

Restart the Jupyter kernel after changing environment variables if the notebook has already been opened. If the notebook supports a deterministic fallback, it can be used without a live Gemini request, according to the notebook's implementation.

## 6. Run the demo

1. Start Jupyter from the repository root:

   ```bash
   jupyter notebook
   ```

   Or use JupyterLab:

   ```bash
   jupyter lab
   ```

2. Open the project notebook (`AbhiudayaPratapSingh.ipynb`, or the actual notebook filename in the repository).
3. Read the notebook's setup and design notes.
4. Run the notebook cells **from top to bottom** in order.
5. Review the claim-level results and the final JSON output cell.

The assignment expects the notebook to execute top-to-bottom without requiring manual code edits between cells. Follow any setup instructions stated in the notebook.

## 7. Policy logic implemented for the assignment

The agent uses the reimbursement rules supplied in the assignment. The key policy checks include:

| Policy area | Assignment rule |
|---|---|
| Meal expenses | Maximum of **$75 per day** |
| Lodging | Maximum of **$200 per night** |
| Ground transportation | Maximum of **$50 per day** |
| Personal expenses | Not eligible for reimbursement |
| Receipts | Required for expenses over **$25** |
| Airfare and lodging receipts | Required regardless of amount |
| Missing required receipt | Route the claim for **MANUAL_REVIEW** |
| Business- or first-class airfare | **MANUAL_REVIEW** |
| Claim submitted more than 30 days after the expense | **MANUAL_REVIEW** |
| Claim total up to $500 | May be auto-approved when policy-compliant |
| Claim total over $500 and up to $2,000 | Manager approval tier, subject to policy compliance |
| Claim total over $2,000 | **MANUAL_REVIEW** |

These are assignment-provided rules, not general legal, tax, or employer-policy advice. The notebook's detailed implementation and policy references determine how each individual claim is handled.

## 8. Agent workflow and design

At a high level, the notebook follows this review process:

1. **Claim intake** — read the supplied claim details and expense information.
2. **Policy grounding** — retrieve or reference the relevant reimbursement rules.
3. **Validation** — check expense categories, limits, dates, receipts, and other required information.
4. **Tool-assisted evaluation** — use the notebook's defined tools/functions to support policy checks and calculations.
5. **Decision generation** — determine whether the claim is eligible, partially eligible, rejected, or requires human review.
6. **Explanation and traceability** — return the approved and deducted amounts, missing documents, policy references, confidence, explanation, and tools used.

The notebook should also include a **Design Notes & Reasoning** section describing assumptions, trade-offs, manual-review cases, and possible improvements, as required by the assignment.

## 9. Expected decision output

The assignment requires the final code cell to produce a JSON array with one result object for each of the five supplied claims. Each object must contain these fields:

```json
{
  "claim_id": "CLM-001",
  "decision": "APPROVE",
  "approved_amount": 0,
  "deducted_amount": 0,
  "missing_docs": [],
  "policy_refs": [],
  "confidence": 0.0,
  "explanation": "Decision explanation",
  "tools_used": []
}
```

The values above are illustrative placeholders, not the actual result for a supplied claim. The `decision` value must be one of:

- `APPROVE`
- `PARTIAL_APPROVE`
- `REJECT`
- `MANUAL_REVIEW`

The notebook should preserve the exact required field names and return one object per supplied claim. Refer to the notebook output for the actual decisions and amounts.

## 10. Results and demonstration

The notebook is the authoritative demonstration of the project. It should show:

- Results for the supplied claims (at least three sample claim outcomes, as requested).
- A minimal results interface or dashboard, if implemented.
- The final structured JSON output.
- Assumptions and limitations.
- Examples of cases escalated for manual review.

Do not treat illustrative JSON in this README as evidence of a live model response. Use the outputs generated by running the notebook.

## 11. Testing and limitations

- Run all notebook cells in sequence to verify the reproducible execution path.
- Check that each of the five supplied claims receives exactly one structured result.
- Confirm that the final JSON contains all required fields and valid decision labels.
- Check that policy caps, receipt requirements, approval thresholds, and manual-review conditions are applied consistently.

**Gemini/API status:** A deterministic fallback path has previously been exercised. A successful live Gemini API run has not been confirmed here. Live execution depends on a valid API key, available model access, network connectivity, and provider quota. If the API request is unavailable or quota-limited, report that accurately and use only the fallback behaviour implemented in the notebook. Do not claim that live Gemini execution was tested unless you have personally verified it.

Other limitations and assumptions should be documented in the notebook's own Design Notes & Reasoning section.

## 12. Responsible use and security

- Never commit API keys, passwords, tokens, or private employee information.
- Use synthetic or assignment-provided claim data for demonstrations.
- Treat the generated decision as a recommendation requiring the appropriate human approval process.
- Review manual-review cases rather than forcing an automated approval.
- Keep the notebook's explanations and policy references available for audit and review.

## 13. Author and submission

**Author:** Abhiudaya Pratap Singh  
**GitHub repository:** https://github.com/Abhi2005-abhi/Travel-Reimbursement-Approval-Agent

For the candidate assignment, submit the shareable GitHub repository link and ensure the required single notebook is present, accessible, and runs from top to bottom. The notebook—not this supplementary README—is the primary assessment deliverable.
