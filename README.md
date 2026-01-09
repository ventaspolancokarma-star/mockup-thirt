<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Camiseta — Frente/Espalda + Texturas (Acid Wash sin luces)</title>

// Ajuste común (fit + centrado)
function getTargetRect(img){
const cw = C.width, ch = C.height;
const iw = img.naturalWidth, ih = img.naturalHeight;
const scale = Math.min(cw/iw, ch/ih);
const w = iw * scale, h = ih * scale;
const x = (cw - w) / 2, y = (ch - h) / 2;
return {x, y, w, h};
}
