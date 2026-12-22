# Fonts

`contas-sans.woff2` is a Latin subset of Mona Sans (variable: width 75–125%, weight 200–900) by
GitHub and Degarism Studio, under the SIL Open Font License 1.1 (`OFL.txt`). "Mona" is a Reserved
Font Name, which a modified version may not use, so the subset carries another name. Made with
fontTools from `ofl/monasans/MonaSans[wdth,wght].ttf` in the google/fonts repository (downloaded
2026-12-21, sha256 `fd6e79634b5ae804a45aac7e2e3c2a325b41291fba59034f4732b0135b8475b3`): the family
name changed in the `name` table, then

```
pyftsubset contas.ttf --flavor=woff2 \
  --layout-features='kern,liga,calt,ccmp,locl,mark,mkmk,case,lnum' \
  --unicodes="U+0000-00FF,U+0131,U+0152-0153,U+02BB-02BC,U+02C6,U+02DA,U+02DC,U+2000-206F,U+20AC,U+2122,U+2190-2193,U+2212,U+2215,U+00D7"
```

`tnum` is left out on purpose: the font's tabular figures bring a slashed zero, which reads as an
eight in a score. The site serves the file from `static/fonts/`, never from a font CDN (D-092).
