# LabelWise – AI-Powered Skincare Ingredient Reader and Explainer

**Read smart. Choose informed.**

## Project Overview
LabelWise is an AI-powered tool that helps users understand skincare product ingredients. It extracts ingredient names from product label images, matches them with a skincare ingredient database, and provides simple explanations.

## Features
- **Ingredient Extraction:** Uses PaddleOCR to extract text from skincare product images.
- **Ingredient Matching:** Identifies ingredients using a structured database.
- **Semantic Search:** Uses Sentence Transformers and cosine similarity to retrieve relevant information.
- **AI-Powered Explanations:** Uses Gemini API to generate easy-to-understand responses.
- **User Interface:** Built using Gradio.

## Technologies Used
Python, PaddleOCR, OpenCV, Pandas, Sentence Transformers, Cosine Similarity, Gemini API, Gradio.

## Project Workflow
Upload Image → OCR → Ingredient Matching → Information Retrieval → AI Explanation

## Project Limitations
- Results depend on image quality and OCR accuracy.
- Only ingredients available in the database can be matched.
- The tool provides informational explanations, not medical advice.

## Author
Vismaya K
