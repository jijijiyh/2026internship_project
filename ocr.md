# Extracting Tomb Inscriptions with EasyOCR and PaddleOCR

## Method 1: EasyOCR
```python
import easyocr
import numpy as np
from PIL import Image, ImageOps

# 1. Initialize EasyOCR reader
reader = easyocr.Reader(['ch_tra', 'en'])

# 2. Open the converted JPG image and fix EXIF rotation
img = Image.open('/Users/ji/Desktop/missionaries/IMG_5496.jpg')
img = ImageOps.exif_transpose(img)

# 3. Run OCR on the image array
result = reader.readtext(np.array(img))

# 4. Print results
for item in result: print(f"Text: {item[1]} | Confidence: {item[2]:.2f}")
```
### Results
![Test Grave: Elizabeth Ferguson](_static/easy_ocrres.png)
* low confidence rating 
* ! = 1
* not reliable
## Method 2: PaddleOCR and StoneOCR 
* Pre-processing
* Batch processing 
* Confidence scoring
```python
import os
import glob
import pandas as pd
from paddleocr import PaddleOCR

# Initialize PaddleOCR with Traditional Chinese support
ocr = PaddleOCR(use_angle_cls=True, lang='chinese_cht', show_log=False)

def process_gravestone_archive():
    desktop_path = os.path.expanduser("~/Desktop/gravestones")
    output_excel = os.path.expanduser("~/Desktop/paddle_gravestone_results.xlsx")
    
    extensions = ('*.jpg', '*.jpeg', '*.png', '*.tiff', '*.webp')
    image_files = []
    for ext in extensions:
        image_files.extend(glob.glob(os.path.join(desktop_path, ext)))
        
    if not image_files:
        print(f"❌ Error: No images found in '{desktop_path}'.")
        return

    print(f"🐼 Found {len(image_files)} images. Extracting pure inscriptions...")
    archive_data = []

    for index, img_path in enumerate(image_files, 1):
        filename = os.path.basename(img_path)
        print(f"▶️ [{index}/{len(image_files)}] Processing: {filename}")
        
        try:
            result = ocr.ocr(img_path)
            
            # Skip if the model didn't find any data on the stone
            if not result or result is None or not result[0]:
                archive_data.append({
                    "File Name": filename, "Line Number": 1,
                    "Extracted Text": "[No text detected]", "Confidence Score": 0.0
                })
                continue
                
            # Safely navigate to the actual text layer, bypassing all metadata settings
            line_idx = 1
            for block in result:
                if block is None: continue
                for line in block:
                    try:
                        # PaddleOCR text lines always end in a text/confidence tuple: ('text', 0.98)
                        text_str = str(line[1][0]).strip()
                        confidence = round(float(line[1][1]), 3)
                        
                        archive_data.append({
                            "File Name": filename, 
                            "Line Number": line_idx,
                            "Extracted Text": text_str, 
                            "Confidence Score": confidence
                        })
                        line_idx += 1
                    except (IndexError, ValueError, TypeError):
                        # Safely skip internal parameters or layout borders
                        continue
                        
        except Exception as e:
            archive_data.append({
                "File Name": filename, "Line Number": 0,
                "Extracted Text": f"ERROR: {str(e)}", "Confidence Score": 0.0
            })

    # Save to final structured Excel spreadsheet
    df = pd.DataFrame(archive_data)
    df.to_excel(output_excel, index=False)
    print(f"\n🎉 Clean Extraction Complete! File written to: {output_excel}")

if __name__ == "__main__":
    process_gravestone_archive()
```
### Results
![Batch Processing: 83 photos](_static/ocr_results.png)
* translates text per line
* not entirely reliable, but it can be used as a guide