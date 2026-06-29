# ICFR-signature-validation
Validating signatures for ICFR review purpose

1. Set up your files

Place your reference signature image (signature_sarmiento.png) in the project root and all evidence documents (JPG/PNG) in the ./evidence/ folder.
2. Load the reference signature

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
