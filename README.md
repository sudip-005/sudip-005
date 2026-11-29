<p align="center"><img src="./assets/engineering-field.svg" width="100%" alt="Sudip Manna · Engineering portfolio · Machine learning and full-stack systems"></p>

<p align="center"><img width="85%" src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;size=21&amp;duration=3400&amp;pause=1200&amp;color=36BCF7&amp;center=true&amp;vCenter=true&amp;width=800&amp;lines=Reconstructing+thermal+satellite+frames;Mapping+traffic+hotspots+around+public+events;Building+interactive+3D+scenes+with+React" alt="Satellite frame interpolation, event traffic analysis and interactive 3D graphics"></p>

<p align="center"><a href="#about-me">About me</a> · <a href="#tech-stack">Tech stack</a> · <a href="#featured-projects">Featured projects</a> · <a href="#activity">Activity</a> · <a href="#connect">Connect</a></p>

## About me

- I work with thermal infrared imagery. In SatFlow, I compare two ways of filling the gap between satellite observations and measure what happens to edges.
- I build geospatial tools that turn scattered measurements into patterns a person can inspect, from traffic hotspots to weather-station alerts.
- I write the service layer behind applications, including order handling, database access and validation for a healthcare marketplace.
- I also work on the visual side. My 3D portfolio uses a render loop to blend daylight, moonlight and fog as the scene changes.

## Tech stack

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?perline=10&amp;i=py,css,js,react,ts,fastapi,sklearn,html,supabase,docker,nextjs,postgres,tailwind,vite,c,firebase,opencv,java,r,threejs&amp;theme=light">
  <img width="81%" src="https://skillicons.dev/icons?perline=10&amp;i=py,css,js,react,ts,fastapi,sklearn,html,supabase,docker,nextjs,postgres,tailwind,vite,c,firebase,opencv,java,r,threejs&amp;theme=dark" alt="Python, CSS, JavaScript, React, TypeScript, FastAPI, scikit-learn, HTML, Supabase, Docker, Next.js, PostgreSQL, Tailwind, Vite, C, Firebase, OpenCV, Java, R, Three.js">
</picture>

<details>
<summary>Where I use these tools</summary>

| Area | Examples from my work |
| --- | --- |
| Imaging and forecasting | OpenCV motion estimation, xarray frame loading, and traffic regression with XGBoost, LightGBM and CatBoost |
| Geospatial and mobile | Leaflet hotspot maps, React Native station views, and scikit-learn anomaly detection |
| APIs and data | FastAPI and Express services, PostgreSQL and Supabase storage, and Firestore volunteer records |
| Interfaces | React Three Fiber scenes, Streamlit dashboards and Plotly analytics |

</details>

## Featured projects

Open a question on a public project card to explore an engineering decision and follow it into the source.

<table>
<tr>
<td width="50%" valign="top">
<sub>WEATHER-STATION MONITORING · PRIVATE</sub>
<h3>Sahasraksha</h3>
<p>A station-health dashboard brings telemetry, anomalies and network status into one view.</p>
<p><code>FastAPI · React · scikit-learn</code></p>
</td>
<td width="50%" valign="top">
<sub>TRAFFIC INTELLIGENCE</sub>
<h3><a href="https://github.com/sudip-005/EventPulse-AI">EventPulse-AI</a></h3>
<p>Groups road delays into hotspots and models how a public event changes congestion.</p>
<p><img alt="XGBoost" src="https://img.shields.io/badge/XGBoost-15384e?style=flat"> <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-263452?style=flat"> <img alt="Leaflet" src="https://img.shields.io/badge/Leaflet-322c52?style=flat"></p>
<a href="https://github.com/sudip-005/EventPulse-AI/blob/main/backend/app/geospatial/clustering.py">Follow a road point</a>
<details><summary>Does every road measurement become part of a hotspot?</summary>
<p>The clustering code skips points labeled as noise. For each remaining cluster, it calculates a center, a radius and a congestion score. Those values describe different properties: location, extent and severity.</p>
<a href="https://github.com/sudip-005/EventPulse-AI/blob/main/backend/app/api/v1/simulation.py">Explore the simulation endpoint</a>
</details>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<sub>MOBILE MONITORING · PRIVATE</sub>
<h3>Sahasraksha-App</h3>
<p>Pairs an Expo mobile client with an API for inspecting suspected weather-sensor failures.</p>
<p><code>Expo · React Native · FastAPI</code></p>
</td>
<td width="50%" valign="top">
<sub>SATELLITE IMAGING</sub>
<h3><a href="https://github.com/sudip-005/PS12">PS12</a></h3>
<p>Reconstructs thermal infrared frames between observations and compares optical flow with a linear baseline.</p>
<p><img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-15384e?style=flat"> <img alt="xarray" src="https://img.shields.io/badge/xarray-263452?style=flat"> <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-322c52?style=flat"></p>
<a href="https://github.com/sudip-005/PS12/blob/main/src/satflow/models/baselines.py">Compare the two baselines</a>
<details><summary>What happens when a cloud moves between observations?</summary>
<p>A linear blend averages the same pixel in both frames. The optical-flow baseline estimates motion in both directions and warps the inputs before blending. To inspect a cloud boundary, compare the predicted and observed gradient magnitudes.</p>
<a href="https://github.com/sudip-005/PS12/blob/main/src/satflow/eval/metrics.py">Inspect the error metrics</a>
</details>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<sub>HEALTHCARE SYSTEMS</sub>
<h3><a href="https://github.com/sudip-005/Med-India">Med-India</a></h3>
<p>Carries a patient’s cart through checkout, order-item creation and failure handling.</p>
<p><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-15384e?style=flat"> <img alt="Express" src="https://img.shields.io/badge/Express-263452?style=flat"> <img alt="Supabase" src="https://img.shields.io/badge/Supabase-322c52?style=flat"></p>
<a href="https://github.com/sudip-005/Med-India/blob/main/backend/src/services/order.service.ts">Trace checkout</a>
<details><summary>What if the order exists but its line items fail to save?</summary>
<p>The checkout service attempts to delete the newly created order and then reports the write failure. Follow that branch alongside the successful checkout path.</p>
<a href="https://github.com/sudip-005/Med-India/blob/main/med_india_postman_collection.json">Browse example requests</a>
</details>
</td>
<td width="50%" valign="top">
<sub>INTERACTIVE GRAPHICS</sub>
<h3><a href="https://github.com/sudip-005/Portfolio">Portfolio</a></h3>
<p>Blends sunlight, moonlight and fog across a Three.js scene with animated wildlife.</p>
<p><img alt="Three.js" src="https://img.shields.io/badge/Three.js-15384e?style=flat"> <img alt="React Three Fiber" src="https://img.shields.io/badge/React%20Three%20Fiber-263452?style=flat"> <img alt="GSAP" src="https://img.shields.io/badge/GSAP-322c52?style=flat"></p>
<a href="https://github.com/sudip-005/Portfolio/blob/main/src/components/Scene.tsx">Inspect the render loop</a>
<details><summary>How does the scene change from daylight to moonlight?</summary>
<p>The render loop blends ambient color and fog as the theme changes. Sun and moon lights each approach a target intensity, letting the transition unfold over several frames.</p>
<a href="https://github.com/sudip-005/Portfolio/blob/main/src/components/PortfolioUI.tsx">Inspect the scene controls</a>
</details>
</td>
</tr>
</table>

## Activity

<a href="https://github.com/sudip-005#js-yearly-contributions"><img src="./assets/activity.svg" width="100%" alt="Open the interactive contribution calendar on GitHub"></a>

[Explore contributions by day](https://github.com/sudip-005#js-yearly-contributions) · [Browse profile commits](https://github.com/sudip-005/sudip-005/commits/HEAD/)

<details>
<summary>How to read the chart</summary>

The four cards use GitHub’s contribution calendar. The line counts commit contributions in 26 consecutive seven-day periods ending today in UTC. The current streak counts consecutive active days through today, and the longest streak covers the displayed twelve months. The chart refreshes twice daily when the scheduled workflow is active.

</details>

## Connect

<!-- Replace each image wrapper with an anchor using your own destination:
     LinkedIn: https://www.linkedin.com/in/YOUR_HANDLE/
     Email: mailto:YOUR_EMAIL
     Portfolio: https://YOUR_PORTFOLIO_DOMAIN/
     Until configured, the badges remain unlinked. -->
<p>
  <img src="https://img.shields.io/badge/LinkedIn-15384e?style=for-the-badge" alt="LinkedIn">
  <img src="https://img.shields.io/badge/Email-253452?style=for-the-badge" alt="Email">
  <img src="https://img.shields.io/badge/Portfolio-322c52?style=for-the-badge" alt="Portfolio">
</p>
