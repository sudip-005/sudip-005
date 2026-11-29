[![Sudip Manna · Machine learning and full-stack systems](assets/engineering-field.svg)](https://sudip-3d-portfolio.web.app/)

# Hi, I’m Sudip Manna

I’m an engineering student who builds computer vision models, geospatial tools and full-stack applications. I like making model outputs easy to inspect. In SatFlow, that means comparing a reconstructed satellite frame with an observation. In EventPulse, it means turning congested road coordinates into a region you can explore on a map.

[![Open 3D portfolio](https://img.shields.io/badge/Open_3D_portfolio-13595C?style=for-the-badge&logo=threedotjs&logoColor=white)](https://sudip-3d-portfolio.web.app/) [![Browse source](https://img.shields.io/badge/Browse_source-273448?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sudip-005?tab=repositories)

[Selected builds](#selected-builds) · [Project index](#project-index) · [Engineering toolkit](#engineering-toolkit) · [GitHub activity](#github-activity)

## Selected builds

### [SatFlow-Interp](https://github.com/sudip-005/PS12)

How much motion is lost between two satellite observations? I compare a linear blend with dense Farnebäck optical flow on thermal infrared frames. A held-out frame lets me measure reconstruction error, structural similarity and edge preservation.

[Compare the baselines](https://github.com/sudip-005/PS12/blob/main/src/satflow/models/baselines.py) · [Inspect the metrics](https://github.com/sudip-005/PS12/blob/main/src/satflow/eval/metrics.py)

### [EventPulse AI](https://github.com/sudip-005/EventPulse-AI)

How do scattered road delays become a hotspot on a map? The clustering engine groups nearby coordinates, filters noise points and summarizes each cluster with a center, radius and congestion score. A simulation endpoint lets the application explore event scenarios.

[Read the clustering code](https://github.com/sudip-005/EventPulse-AI/blob/main/backend/app/geospatial/clustering.py) · [Explore the simulation API](https://github.com/sudip-005/EventPulse-AI/blob/main/backend/app/api/v1/simulation.py)

### [Med India](https://github.com/sudip-005/Med-India)

What happens between a patient’s cart and a pharmacy order? A TypeScript service calculates totals, records order items and rolls back the order if writing its items fails. The database schema and Postman collection make the workflow easier to follow.

[Trace checkout](https://github.com/sudip-005/Med-India/blob/main/backend/src/services/order.service.ts) · [Inspect the request collection](https://github.com/sudip-005/Med-India/blob/main/med_india_postman_collection.json)

### [Plant Disease Detection](https://github.com/sudip-005/Plant-Disease-Detection-CNN-and-YOLO-)

How does a leaf image become a disease label? The inference code combines YOLO detection with a PyTorch CNN. Its entry point shows how images are resized and normalized, and how model outputs map to crop-specific conditions.

[Inspect inference](https://github.com/sudip-005/Plant-Disease-Detection-CNN-and-YOLO-/blob/main/main.py) · [Read the model loader](https://github.com/sudip-005/Plant-Disease-Detection-CNN-and-YOLO-/blob/main/model_loader.py)

### [3D Developer Portfolio](https://github.com/sudip-005/Portfolio)

How do you move a scene from daylight to moonlight without a hard cut? A React Three Fiber render loop interpolates lighting and fog while separate components draw birds, butterflies and vegetation.

[Inspect the scene](https://github.com/sudip-005/Portfolio/blob/main/src/components/Scene.tsx) · [Explore the interface](https://github.com/sudip-005/Portfolio/blob/main/src/components/PortfolioUI.tsx)

## Project index

Expand an area to explore the rest of my public work.

<details>
<summary><strong>Forecasting and vision</strong></summary>

- [Traffic_Demand](https://github.com/sudip-005/Traffic_Demand) — Follow historical traffic records through feature engineering, model training and prediction export.
- [face-recognition](https://github.com/sudip-005/face-recognition) — Collect images, build ArcFace embeddings and evaluate recognition on test images.
- [Data_Analytics](https://github.com/sudip-005/Data_Analytics) — Explore introductory data exercises in Python and R.

</details>

<details>
<summary><strong>Community and web applications</strong></summary>

- [E-Sehat](https://github.com/sudip-005/E-Sehat) — Explore appointment, doctor and kiosk interfaces for rural telemedicine.
- [NPF-Volunteer-Management-System](https://github.com/sudip-005/NPF-Volunteer-Management-System) — Track volunteer hours and certificate eligibility with Streamlit and Firestore.
- [sudip-005.github.io](https://github.com/sudip-005/sudip-005.github.io) — Browse the HTML and CSS source for my GitHub Pages portfolio.

</details>

<details>
<summary><strong>Algorithms and language practice</strong></summary>

- [DSA](https://github.com/sudip-005/DSA) — Python solutions for sorted arrays, Roman numerals and integer operations.
- [python_programs](https://github.com/sudip-005/python_programs) — Algorithm-design assignments in Python.
- [C_Programs](https://github.com/sudip-005/C_Programs) — Algorithm-design exercises in C.
- [Java_Programs](https://github.com/sudip-005/Java_Programs) — Programming assignments covering arrays, constructors and string handling.

</details>

## Engineering toolkit

| Area | Tools I use | Where to see them |
| --- | --- | --- |
| Image processing | Python, NumPy, OpenCV, PyTorch | Frame warping in SatFlow and leaf-image inference in Plant Disease Detection |
| Geospatial analysis | scikit-learn, DBSCAN, HDBSCAN, geopy | Distance-based clustering and hotspot summaries in EventPulse |
| Services and storage | TypeScript, Express, PostgreSQL, Supabase | Patient carts, order items and checkout in Med India |
| Data applications | Streamlit, pandas, Plotly, Firestore | Volunteer hours, analytics and eligibility reports in NPF |
| Interactive graphics | React, Three.js, React Three Fiber | Lighting, fog and animated scene components in my portfolio |

## GitHub activity

[![Daily contributions over the last month. Open the interactive contribution calendar.](https://github-readme-activity-graph.vercel.app/graph?username=sudip-005&bg_color=101e2b&color=b9d5d5&line=64d7ba&point=b4adff&area_color=235956&area=true&hide_border=true&custom_title=Daily%20contributions)](https://github.com/sudip-005#js-yearly-contributions)

[Open the contribution calendar](https://github.com/sudip-005#js-yearly-contributions) to select a day or year. For a project-level view, explore its commit graph or open its latest changes.

| Project | Commit history | Latest commit |
| --- | --- | --- |
| SatFlow-Interp | [Explore commit graph](https://github.com/sudip-005/PS12/graphs/commit-activity) | [![Last commit to SatFlow-Interp](https://img.shields.io/github/last-commit/sudip-005/PS12?label=updated&color=226b63)](https://github.com/sudip-005/PS12/commits/main/) |
| EventPulse AI | [Explore commit graph](https://github.com/sudip-005/EventPulse-AI/graphs/commit-activity) | [![Last commit to EventPulse AI](https://img.shields.io/github/last-commit/sudip-005/EventPulse-AI?label=updated&color=226b63)](https://github.com/sudip-005/EventPulse-AI/commits/main/) |
| 3D portfolio | [Explore commit graph](https://github.com/sudip-005/Portfolio/graphs/commit-activity) | [![Last commit to 3D portfolio](https://img.shields.io/github/last-commit/sudip-005/Portfolio?label=updated&color=226b63)](https://github.com/sudip-005/Portfolio/commits/main/) |
