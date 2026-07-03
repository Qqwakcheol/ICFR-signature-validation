# ICFR-signature-validation
Validating signatures for ICFR review purpose

**Coding flow **
1. Preparation:
**encode_image:**
Reads image file-->
Converts to binary-->
Encodes to Base64 -->
 Returns (Base64_String, Media_Type).

2. Core Audit Loop
**check_signature_in_evidence:**
Prepares the 3 inputs (Reference signature, Evidence doc, Prompt)-->
Send data to Claude via API-->
Response-->
Turns the response into json and assigns file name

3. Batch Management
**scan_evidence_batch:**
Iteration: Loops through the ./evidence folder directory--> 
Error Handling: Catches exceptions per file; stores status in lists (missing_files_report, error_files_report)--> 
Aggregation: Tallies found_count, not_found_count, and error_count.

4. Final Output
Reporting: Prints structured console dashboard displaying:
**Verification results** per file.
**Detailed summary** of failures/errors.


**Logical Flow**
1. Files setup
I. Signature image (signature_sarmiento.png) in the project root
II. All evidence documents (JPG/PNG) in the ./evidence/ folder.

2. Reference signature loading
The script reads the reference signature file and encodes it to base64 for API transmission.

3. Collect evidence files
The script automatically scans the ./evidence/ directory and collects all .jpg, .jpeg, and .png files into a list.

4. Send images to Claude Vision API (per file)
For each evidence file, the script sends two images to the Claude API in a single request — the reference signature and the evidence document — along with a prompt instructing the model to determine whether the document contains a matching or similar signature.

5. Parse the response

Claude returns a structured JSON response containing:

found — whether a matching signature was detected
confidence — how certain the model is (high, medium, or low)
location — where in the document the signature appears
reasoning — a brief explanation of the judgment

6. Print results to console
Results for each file are printed immediately after processing, showing the detection status, confidence level, location, and reasoning.

7. Print summary
After all files are processed, a summary shows the total count of files where the signature was found, not found, or errored.

# Prerequisite
Python version

Python 3.8 or higher is required.
Anthropic API key

You need a valid Anthropic API key. Set it as an environment variable before running the script:
bashexport ANTHROPIC_API_KEY="sk-..."
Dependencies

Install the required Python package:
bashpip install anthropic
Supported file formats

Evidence documents and the reference signature must be in one of the following formats: .jpg, .jpeg, .png
File structure

The following directory structure is expected before running the script:
project/
├── signature_checker.py
├── signature_sarmiento.png   ← reference signature
└── evidence/
    ├── branch_01.jpg
    ├── branch_02.png
    └── ...
