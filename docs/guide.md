# ARA 2607 — Earth Cartographer · Volcanoes: Detailed Usage Guide

![ARA 2607 banner](banner.svg)

## English

### Purpose
ARA 2607 is a local-first, trilingual (EN/PT/ES) earth & climate agent for an **earth cartographer** mapping volcanoes. It helps plan map layers, record field observations with coordinates, and explain hazard zones clearly — in the browser, offline, with no account or server. Open `index.html` or the GitHub Pages site and choose EN, PT, or ES.

### Building a volcano map
1. **Base and datum:** record the coordinate system, scale, north arrow, and data dates. A hazard map without a date misleads after the next eruption.
2. **Landform layers:** crater and caldera rims, lava flows by age, fissure vents, domes, ash deposits, and drainage lines where lahars travel. Use contour interval and hillshade choices that reveal radial drainage on a cone.
3. **Hazard layers:** pyroclastic-flow, lahar, ashfall, gas, and ballistic zones, each with its source and uncertainty. Never draw a hard boundary where the science gives a gradient — use bands and labels.
4. **People layers:** settlements, roads, bridges, schools, hospitals, water intakes, and evacuation routes that avoid drainages. Check place names in all three languages with local usage.

### Field checking
Log GPS points for new deposits, cracked roads, and changed river channels, with photos and timestamps. Mark what you verified, what you inferred from imagery, and what remains unknown. Respect exclusion zones; map from safe viewpoints and official data.

### Publishing
Export a legend that a non-specialist can read, state the alert level and date on the map face, and archive versions. Run `node tests/run.mjs` to verify EN/PT/ES parity and volcano content before sharing.

---

## Português (pt-BR)

### Finalidade
O ARA 2607 é um agente de terra e clima local-first e trilíngue (EN/PT/ES) para um **cartógrafo da Terra** que mapeia vulcões. Ele ajuda a planejar camadas de mapa, registrar observações de campo com coordenadas e explicar zonas de perigo com clareza — no navegador, offline, sem conta ou servidor. Abra `index.html` ou o site no GitHub Pages e escolha EN, PT ou ES.

### Construindo um mapa vulcânico
1. **Base e datum:** registre sistema de coordenadas, escala, seta do norte e datas dos dados. Um mapa de perigo sem data engana após a próxima erupção.
2. **Camadas de relevo:** bordas de cratera e caldeira, fluxos de lava por idade, fissuras, domos, depósitos de cinza e drenagens por onde descem lahares. Use curvas de nível e sombreamento que revelem a drenagem radial de um cone.
3. **Camadas de perigo:** zonas de fluxo piroclástico, lahar, queda de cinza, gás e balísticos, cada uma com fonte e incerteza. Nunca desenhe limite rígido onde a ciência dá um gradiente — use faixas e rótulos.
4. **Camadas humanas:** povoados, estradas, pontes, escolas, hospitais, captações de água e rotas de evacuação que evitem drenagens. Confira nomes de lugares nos três idiomas com o uso local.

### Verificação em campo
Registre pontos GPS de novos depósitos, estradas rachadas e canais alterados, com fotos e horários. Marque o que verificou, o que inferiu de imagens e o que permanece desconhecido. Respeite zonas de exclusão; mapeie de mirantes seguros e dados oficiais.

### Publicação
Exporte uma legenda legível para não especialistas, indique nível de alerta e data na face do mapa e arquive versões. Rode `node tests/run.mjs` para verificar paridade EN/PT/ES e conteúdo vulcânico antes de compartilhar.

---

## Español

### Propósito
ARA 2607 es un agente de tierra y clima local-first y trilingüe (EN/PT/ES) para un **cartógrafo de la Tierra** que mapea volcanes. Ayuda a planificar capas de mapa, registrar observaciones de campo con coordenadas y explicar zonas de peligro con claridad, en el navegador, sin conexión, sin cuenta ni servidor. Abre `index.html` o el sitio de GitHub Pages y elige EN, PT o ES.

### Construir un mapa volcánico
1. **Base y datum:** registra sistema de coordenadas, escala, flecha del norte y fechas de los datos. Un mapa de peligro sin fecha engaña tras la próxima erupción.
2. **Capas de relieve:** bordes de cráter y caldera, coladas de lava por edad, fisuras, domos, depósitos de ceniza y drenajes por donde bajan los lahares. Usa curvas de nivel y sombreado que revelen el drenaje radial de un cono.
3. **Capas de peligro:** zonas de flujo piroclástico, lahar, caída de ceniza, gas y balísticos, cada una con fuente e incertidumbre. Nunca dibujes un límite rígido donde la ciencia da un gradiente: usa bandas y etiquetas.
4. **Capas humanas:** pueblos, carreteras, puentes, escuelas, hospitales, captaciones de agua y rutas de evacuación que eviten drenajes. Revisa topónimos en los tres idiomas con el uso local.

### Verificación en campo
Registra puntos GPS de nuevos depósitos, carreteras agrietadas y cauces alterados, con fotos y horas. Marca lo verificado, lo inferido de imágenes y lo desconocido. Respeta las zonas de exclusión; mapea desde miradores seguros y datos oficiales.

### Publicación
Exporta una leyenda legible para no especialistas, indica nivel de alerta y fecha en el mapa y archiva versiones. Ejecuta `node tests/run.mjs` para verificar paridad EN/PT/ES y contenido volcánico antes de compartir.
