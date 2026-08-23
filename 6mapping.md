# Mapping the Children's Graveyard 
## Worfklow

### **Qfield → QGIS**
![Qfield Sync](_static/qfield_sync.png)

Select the folder where the project is stored - the exported zip from QGIS application to the desktop. 

**Note:** Make sure these files in the project: (1) **gpkg**, (2) **qgz** and (3) **DCIM folder** where all photos are stored.
#### **Challenges of using QField and QGIS**
1. **Locations in QField are not 100% accurate.** Sometimes it could be off by a few meters. Likewise, since users can easily drop pins while using the application, there is a high probability of accidentally pinning the wrong coordinates. 
2. **The tricky attribute table.** Since QField works differently from QGIS, the displayed photos in QField Project does not appear the same when first rendered in Folium. Some of the photos were in the wrong gravestone (pin). The photos were jumping from grave to grave. In short, they were jumbled. The solution: the gpkg file, geopandas and the project's attribute table! 
### **Run Python Script**
Requirement: (1) **folium**, (2) **geopanda**
```{warning}
**Note:** Make sure to have geojson file and DCIM in the same project folder. Likewise, check attribute table of the geopackage.
```

```python
import geopandas as gpd
import pandas as pd
import folium
import os
import base64
from io import BytesIO
from PIL import Image
from folium.plugins import MarkerCluster

notes_gdf = gpd.read_file("notes.gpkg", layer="notes_point")
photos_gdf = gpd.read_file("notes.gpkg", layer="notes_attachments")

POINT_UUID_COL = 'uuid'
PARENT_UUID_COL = 'note_uuid'
PHOTO_PATH_COL  = 'media'

def image_to_base64_thumb(path, max_size=(300, 300)):
    if pd.isna(path) or not path:
        return ""
    
    path_str = str(path).strip()
    if not os.path.exists(path_str):
        alt_path = os.path.join(os.getcwd(), path_str)
        if os.path.exists(alt_path):
            path_str = alt_path
        else:
            return f'<div style="color:red;"><small>File not found</small></div>'
    
    try:
        with Image.open(path_str) as img:
            img.thumbnail(max_size)
            buffered = BytesIO()
            img.save(buffered, format="JPEG", quality=80)
            b64_string = base64.b64encode(buffered.getvalue()).decode('utf-8')
            return f'<img src="data:image/jpeg;base64,{b64_string}" style="border-radius:4px; margin-bottom:5px;"><br>'
    except Exception:
        return f'<div style="color:red;"><small>Error loading image</small></div>'

photos_gdf['photo_html'] = photos_gdf[PHOTO_PATH_COL].apply(image_to_base64_thumb)

grouped_photos = photos_gdf.groupby(PARENT_UUID_COL)['photo_html'].apply(''.join).reset_index()

merged_gdf = notes_gdf.merge(
    grouped_photos,
    left_on=POINT_UUID_COL,
    right_on=PARENT_UUID_COL,
    how='left'
)
merged_gdf['photo_html'] = merged_gdf['photo_html'].fillna('<i>No photo attached</i>')

if merged_gdf.crs and merged_gdf.crs.to_epsg() != 4326:
    merged_gdf = merged_gdf.to_crs(epsg=4326)

enter_y = merged_gdf.geometry.y.mean()
center_x = merged_gdf.geometry.x.mean()
m = folium.Map(location=[center_y, center_x], zoom_start=16)

marker_cluster = MarkerCluster().add_to(m)

for _, row in merged_gdf.iterrows():
    if row.geometry is not None:
        title = row['title'] if pd.notnull(row['title']) and row['title'] else 'Observation'
        note_text = row['note'] if pd.notnull(row['note']) and row['note'] else 'No custom note entered'
        
        popup_html = f"""
        <div style="font-family: sans-serif; min-width: 200px; max-width: 300px;">
            <h4 style="margin: 0 0 5px 0; color: #2c3e50;">{title}</h4>
            <div style="margin: 0 0 10px 0; font-size: 13px; background: #f4f6f7; padding: 8px; border-radius: 4px; border-left: 3px solid #3498db;">
                <b>Note:</b> {note_text}
            </div>
            {row['photo_html']}
        </div>
        """
        
        folium.Marker(
            location=[row.geometry.y, row.geometry.x],
            popup=folium.Popup(popup_html, max_width=320),
            tooltip=title
        ).add_to(marker_cluster) 

m

m.save ("name.html")
```

Once the html file is successfully created, place HTML file in _static folder and embed it into the .md file using **iFrame**: 
```python
<iframe src="/_static/name.html" width="100%" height="500px" frameborder="0" scrolling="no"></iframe>
```

**Tips**
* base64 embeds photos into html. Ergo, no need to worry about broken image paths!!
* Python Pillow (PIL) shrinks image down into thumbnails before embedding them (before base64)