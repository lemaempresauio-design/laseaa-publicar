# LASÉAA · videos para publicar con Metricool

Repositorio SOLO del cliente **LASÉAA** (Instagram `@laseaa.laserclinic`, Quito). No subir aquí
videos de otros clientes (lafedelabiblia tiene su propio repo `lafedelabiblia-publicar`).

## Para qué sirve
Metricool necesita una URL pública del video para programarlo. Cada video se sube a `videos/`
y se programa con su URL raw:

```
https://raw.githubusercontent.com/lemaempresauio-design/laseaa-publicar/main/videos/<archivo>
```

El repositorio tiene que ser **público** para que esa URL funcione.

## Metricool
- Marca: **laseaa quito**, `blogId` **5171945**, zona horaria **America/Guayaquil**.
- Redes conectadas: **Instagram** (`laseaa.laserclinic`, tipo REEL) y **Facebook** (página 499588833818732, tipo REEL).
  No tiene TikTok ni YouTube conectados en Metricool.
- Portada: `videoCoverMilliseconds` según lo que pida el cliente (por defecto 1500).

## Pasos por video
1. Copiar el video final a `videos/` con nombre sin espacios raros (`AAAA-MM-DD-tema.mp4`).
2. `git add`, commit y push a `main` (GitHub acepta archivos de hasta 100 MB).
3. Comprobar que la URL raw responde (HTTP 200) antes de programar.
4. Programar en Metricool (blogId 5171945) en Instagram y Facebook con el copy aprobado.
5. Avisar con una tabla: red, fecha, hora y enlace del planificador.

Los copys aprobados se guardan en `copys.md` (el más nuevo arriba).
