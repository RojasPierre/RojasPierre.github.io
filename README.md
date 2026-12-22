# Proyecta Lleida — Portafolio Web Estático (M6 · GitHub Pages)

Sitio web estático del estudio técnico simulado **Proyecta Lleida** (Arquitectura Técnica y Digitalización 3D), desarrollado como entregable **M6** de la asignatura de *Informática* del Grado en Arquitectura Técnica y Edificación (**EPS · Universitat de Lleida**).

- **Autor:** Jeeimy Pierre Rojas Hidalgo
- **Contacto académico:** `jrh4@alumnes.udl.cat`
- **Perfil GitHub:** https://github.com/RojasPierre
- **URL prevista en GitHub Pages:** `https://rojaspierre.github.io/proyecta-lleida/` *(ajustar al nombre exacto del repositorio al activar GitHub Pages desde la rama `main` / raíz)*

---

## Estructura del repositorio

```text
M6_Web_Portfolio/
├── index.html                           # Inicio: identidad, logotipo SVG, KPIs y servicios
├── projectes.html                       # Encargos M3 y M4 (Sketchfab), 3 propuestas IA y 6 gráficos M1/M5
├── contacte.html                        # Contacto académico y política de ciberseguridad/privacidad (M2)
├── equip/
│   └── index.html                       # Ficha del técnico responsable, hardware validado y metodología
├── css/
│   └── estil.css                        # Hoja de estilos única, limpia y responsive (sin dependencias externas)
├── img/
│   ├── g1-tiempos-fase.png              # M5 · Tiempos de procesamiento por fase
│   ├── g2-telemetria-ram-gpu.png        # M5 · Curvas reales de RAM, CPU, GPU y VRAM
│   ├── g3-almacenamiento-proyectos.png  # M5 · Comparativa de almacenamiento en disco
│   ├── g4-validacion-metrica.png        # M5 · Validación métrica (%) M3 vs. M4
│   ├── g5-opendata-eficiencia-lleida.png# M5 · Open Data ICAEN (20 545 certificados en Lleida)
│   ├── g6-desglose-tco-m1.png           # M1 · Desglose TCO del despacho a 3 años
│   ├── m4-propuesta-1-nordica.jpeg      # M4 · Reforma IA Propuesta 1 (< 400 KB, sin EXIF)
│   ├── m4-propuesta-2-contemporanea.jpeg# M4 · Reforma IA Propuesta 2 (< 400 KB, sin EXIF)
│   └── m4-propuesta-3-integral.jpeg     # M4 · Reforma IA Propuesta 3 (< 400 KB, sin EXIF)
└── README.md
```

---

## Enlaces a modelos 3D y cuaderno reproducible

- **Perfil Sketchfab:** https://sketchfab.com/JeeimyPierre
- **Modelo 3D M3_Banco (Exterior — Escenario C):** https://skfb.ly/pRCEw
- **Modelo 3D M4_Dormitorio (Interior):** https://skfb.ly/pRCED
- **Cuaderno Maestro Google Colab (M1, M3, M4 y M5):** https://colab.research.google.com/drive/1hxL1lOUEIdDb9NywCkhr_8VJDfI5cJhS?usp=sharing

---

## Nota de privacidad, higiene web y transparencia IA

- **Sin datos personales sensibles:** no se incluye teléfono particular, dirección física ni correo personal privado. El único correo real de contacto es el académico (`jrh4@alumnes.udl.cat`), aclarando que `contacto@proyectalleida.com` es una dirección ficticia del estudio simulado.
- **Imágenes optimizadas y sin geolocalización:** todas las imágenes de `img/` pesan menos de **500 KB**, usan nomenclatura web en minúsculas sin espacios ni acentos y han sido verificadas con **0 etiquetas EXIF y 0 campos GPS**.
- **Sin archivos pesados en el repositorio:** se excluyen deliberadamente modelos `.glb`, nubes `.ply`, proyectos `.psx`, datasets `.csv` pesados y capturas brutas de `fotos_metashape/`.
- **Transparencia IA (T8):** cada propuesta visual de reforma de M4 incluye explícitamente el pie obligatorio indicando que ha sido generada con IA (*Gemini Nano Banana 3*) y que no representa el estado actual.
