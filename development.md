# IRIS Project Development Notes and Team Sharing  



**Date**: 2025-09-22  
**Topic**: Applying IRIS (Inverse Rendering of Indoor Scenes from LDR Images) to Real-World Data and Extending Toward Outdoor-Aware Relighting  

---

## 1. IRIS Overview
- **Inputs**: Multi-view LDR images + known geometry mesh.  
- **Outputs**:  
  - Materials (albedo/roughness/metallic)  
  - Spatially-varying HDR illumination field (with emitter modeling)  
  - Camera response function (CRF)  
- **Characteristics**: Per-scene optimization (similar to NeRF), not trained once for universal use.  
- **Limitations**: Designed for indoor scenes; outdoor light (through windows) is treated as emissive patches, without explicit sky/sun modeling.  

---

## 2. Mesh Sources
- In the paper: geometry reconstructed using **BakedSDF + normal supervision (MonoSDF)**.  
- In practice:  
  - **Scaniverse**: exports mesh (OBJ/PLY/GLTF…), with UV and texture, but no camera poses or original frames.  
  - **Colmap**: reconstructs camera poses and dense point cloud from photos, then meshing.  
  - **Polycam Raw Export**: provides **image frames + camera poses (JSON) + mesh + depth** → closest to IRIS input requirements.  

---

## 3. Camera Pose Problem
- **Regular iPhone photos**: EXIF only (focal length etc.), no poses → need Colmap for SfM.  
- **Scaniverse exports**: mesh + baked texture only, no trajectory.  
- **Polycam Raw Data**: contains `images/` and per-frame camera JSON (fx, fy, cx, cy, extrinsics). ✅ Can directly feed IRIS.  

---

## 4. Outdoor Light Limitations and Extensions
- IRIS models windows as bright emissive surfaces, losing real directionality → shadows not realistic.  
- **Extension direction**:  
  - Automatically detect window faces (semantic + geometric + photometric cues).  
  - Prevent windows from being classified as emitters; instead treat them as **portals (glass surfaces)**.  
  - Inject **external HDR environment or parametric sky model** (sun azimuth/elevation, turbidity, intensity).  
  - Simplify glass properties (transmittance, IOR, roughness).  
- Applications: daylight simulation, time/weather relighting.  

---

## 5. Practical Workflow (Minimal Viable Pipeline)
1. **Data Capture**  
   - Use Polycam with Raw Export (images + cameras + mesh).  
2. **Data Preparation**  
   - Convert mesh to `mesh.ply`.  
   - Convert Polycam JSON into IRIS `cameras.json`.  
   - Organize into IRIS dataset structure:  
     ```
     DATASET_ROOT/
       scene_name/
         images/
         mesh.ply
         cameras.json
     ```  
3. **Run IRIS**  
   - `slf_bake.py` → `extract_emitter_ldr.py` → `train_brdf_crf.py` → `bake_shading.py`  
4. **Use Results**  
   - Indoor relighting and virtual object insertion.  
   - Later extend with “windows = portals + external HDRI” for outdoor-aware relighting.  

---

## 6. R&D Roadmap
**Short term**  
- Write Polycam→IRIS conversion script.  
- Run minimal IRIS pipeline on real data.  

**Mid term**  
- Automated window detection (semantic + geometric + brightness fusion).  
- Modify IRIS renderer to add portal sampling.  
- Integrate external HDRI/sky model.  

**Long term**  
- Glass/shading models (transmittance, scattering).  
- Support temporal outdoor lighting changes.  
- Integration with occupant Avatar + natural language control (e.g., “set time to 5pm”).  

---

## 7. Key Sharing Points
- IRIS = **per-scene optimization**, not a universal pre-trained model.  
- **Scaniverse mesh + Polycam raw data** can directly power IRIS.  
- Outdoor light is weakly modeled → research opportunity: **window detection + external HDR portals**.  
- Workflow:  
  - Capture with Polycam → IRIS pipeline → relighting  
  - Extension: portals + HDR sky → daylight-aware relighting  

---
