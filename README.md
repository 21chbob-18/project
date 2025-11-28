# project
from fastapi import FastAPI, File, UploadFile
import pytesseract
from pdf2image import convert_from_bytes
from PIL import Image
import re
import cv2
import numpy as np

app = FastAPI()

# -------------------
# IMAGE PREPROCESSING
# -------------------
def preprocess_image(image):
    gray = cv2.cvtColor(np.array(image), cv2.COLOR_BGR2GRAY)
    blur = cv2.GaussianBlur(gray,(5,5),0)
    thresh = cv2.adaptiveThreshold(
        blur,255,cv2.ADAPTIVE_THRESH_MEAN_C,
        cv2.THRESH_BINARY,11,2
    )
    return thresh

# ------
# OCR
# ------
def extract_text_from_pdf(pdf_bytes):
    pages = convert_from_bytes(pdf_bytes)
    full_text = ""

    for page in pages:
        processed = preprocess_image(page)
        text = pytesseract.image_to_string(processed)
        full_text += text + "\n"

    return full_text

# ------------------
# LINE ITEM DETECTOR
# ------------------
def extract_line_items(text):
    lines = text.split("\n")
    items = []

    pattern = re.compile(r"(.+?)\s+(\d+[.,]?\d*)$")

    for line in lines:
        match = pattern.search(line)
        if match:
            name = match.group(1).strip()
            amount = float(match.group(2).replace(",", ""))
            items.append({
                "description": name,
                "amount": amount
            })

    return items

# -------------------
# SUBTOTAL DETECTION
# -------------------
def detect_subtotal(text):
    match = re.search(r"(subtotal|sub-total|sub total)\s*[:\-]?\s*(\d+[.,]?\d*)", text, re.I)
    if match:
        return float(match.group(2).replace(",", ""))
    return None

# -------------------
# TOTAL CALCULATOR
# -------------------
def calculate_total(items):
    return round(sum(item["amount"] for item in items),2)

# -------------------
# JSON BUILDER
# -------------------
def build_json(items, text):
    subtotal = detect_subtotal(text)
    final_total = calculate_total(items)

    return {
        "line_items": items,
        "subtotal": subtotal,
        "final_total": final_total
    }

# -------------------
# API ENDPOINT
# -------------------
@app.post("/upload")
async def upload_bill(file: UploadFile = File(...)):
    pdf_bytes = await file.read()

    text = extract_text_from_pdf(pdf_bytes)
    items = extract_line_items(text)
    output = build_json(items, text)

    return output
