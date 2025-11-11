<div align="center">

<pre><code>
   _____ ______ _______ _______ _____ _   _  _____  _____       __  _____  ______ _____ _               _____ ______  _____ 
  / ____|  ____|__   __|__   __|_   _| \ | |/ ____|/ ____|     / / |  __ \|  ____/ ____| |        /\   / ____|  ____|/ ____|
 | (___ | |__     | |     | |    | | |  \| | |  __| (___      / /  | |__) | |__ | |  __| |       /  \ | |  __| |__  | (___  
  \___ \|  __|    | |     | |    | | | . ` | | |_ |\___ \    / /   |  _  /|  __|| | |_ | |      / /\ \| | |_ |  __|  \___ \ 
  ____) | |____   | |     | |   _| |_| |\  | |__| |____) |  / /    | | \ \| |___| |__| | |____ / ____ \ |__| | |____ ____) |
 |_____/|______|  |_|     |_|  |_____|_| \_|\_____|_____/  /_/     |_|  \_\______\_____|______/_/    \_\_____|______|_____/ 
                                                                                                                            
                                                                                                                            
                                                                                                     
</code></pre>

</div>

# 🎛️ Presets Instruments · Instrument Profiles

Cette section résume les **profils intégrés à ZeSolver** pour estimer le **champ de vue (FOV)**, l’**échantillonnage** et les **recommandations d’index**.  
Les calculs supposent un **binning 1×1** et les réducteurs indiqués.

> 🇬🇧 *This section summarizes ZeSolver’s built-in presets for estimating field of view, image scale, and recommended index settings.  
All calculations assume 1×1 binning and the specified focal reducers.*

---

## 🔭 Seestar S50

| Paramètre | Valeur |
|------------|---------|
| Capteur / Sensor | Sony IMX462 couleur (1/2.8") |
| Résolution / Resolution | 1920 × 1080 px |
| Taille de pixel / Pixel size | 2.9 µm |
| Focale effective / Effective focal length | ≈ 250 mm |
| Échantillonnage / Image scale | 206.265 × 2.9 / 250 = **2.39 ″/px** |
| Champ de vue / FOV | H ≈ **1.28°**, V ≈ **0.72°**, Diag ≈ **1.46°** |

**Recommandations d’index / Index recommendations**
- `mag_cap` ≈ **15.0**  
- `quads`: **M + S** (favoriser **M**)  
- `local_brightness`: sur **M**  
- `max_quads_per_tile` ≈ **3500**

---

## 🔭 Seestar S30

| Paramètre | Valeur |
|------------|---------|
| Capteur / Sensor | Sony IMX462 couleur |
| Résolution / Resolution | 1920 × 1080 px |
| Taille de pixel / Pixel size | 2.9 µm |
| Focale effective / Effective focal length | ≈ 380 mm |
| Échantillonnage / Image scale | 206.265 × 2.9 / 380 ≈ **1.57 ″/px** |
| Champ de vue / FOV | H ≈ **0.84°**, V ≈ **0.47°**, Diag ≈ **0.96°** |

**Recommandations d’index / Index recommendations**
- `mag_cap` ≈ **15.0**  
- `quads`: **M + S** (favoriser **M**)  
- `local_brightness`: sur **M**  
- `max_quads_per_tile` ≈ **3500**

---

## 🔭 Celestron C11 + 0.63× + ASI533MC

| Paramètre | Valeur |
|------------|---------|
| Capteur / Sensor | Sony IMX533 (carré / square) |
| Résolution / Resolution | 3008 × 3008 px |
| Taille de pixel / Pixel size | 3.76 µm |
| Focale effective / Effective focal length | 2800 × 0.63 = **1764 mm** |
| Échantillonnage / Image scale | 206.265 × 3.76 / 1764 ≈ **0.44 ″/px** |
| Champ de vue / FOV | H ≈ V ≈ **0.368°**, Diag ≈ **0.52°** |

**Recommandations d’index / Index recommendations**
- `mag_cap` ≈ **16.5**  
- `quads`: **M + S denses**  
- `local_brightness`: sur **M** et **S**  
- `max_quads_per_tile` ≈ **4500**

---

((*## 🔭 Celestron C11 + 0.63× + ASI294MC*))

| Paramètre | Valeur |
|------------|---------|
| Capteur / Sensor | Sony IMX294 |
| Résolution / Resolution | 4144 × 2822 px |
| Taille de pixel / Pixel size | 4.63 µm |
| Focale effective / Effective focal length | **1764 mm** |
| Échantillonnage / Image scale | 206.265 × 4.63 / 1764 ≈ **0.54 ″/px** |
| Champ de vue / FOV | H ≈ **0.623°**, V ≈ **0.425°**, Diag ≈ **0.75°** |

**Recommandations d’index / Index recommendations**
- `mag_cap` ≈ **15.5** *(essai 16.0–16.5 si échec)*  
- `quads`: **M** *(base)*, activer **S** si nécessaire  
- `local_brightness`: sur **M/S**  
- `max_quads_per_tile` ≈ **3000–4000**

---

((*### 📝 Notes / Remarks*))

- Les valeurs de **focale effective** et **scale** sont indicatives — ajustez selon votre montage réel *(backfocus, binning, réducteurs...)*.  
  > *Values for focal length and image scale are approximate; adjust according to your setup (backfocus, binning, reducers...).*

- Dans **ZeSolver** :  
  > Menu → *Presets d’instruments* → choisir un preset → **Calculer (Par FOV)**  
  *(In ZeSolver: open Instrument Presets → select profile → Calculate by FOV)*  

- Les champs `mag_cap`, `quads`, `max_quads_per_tile` sont appliqués aux paramètres de **construction d’index (build phase)**.


