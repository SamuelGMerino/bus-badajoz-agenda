# bus-badajoz-agenda

Datos de la tarjeta «Este fin de semana en Badajoz» de la app Bus Badajoz.

- `agenda.json` lo actualiza cada jueves una tarea programada de Claude.
- Solo eventos **confirmados en la web oficial** del sitio u organizador. Nada de agendas de terceros.
- Solo hechos: título, días, hora, lugar, precio y enlace a la fuente. Sin descripciones ni fotos.
- La app vuelve a comprobarlo todo (fin de semana correcto, dominio oficial) y oculta la tarjeta si los datos no son de este fin de semana.

## Formato

```json
{
  "sabado": "AAAA-MM-DD",
  "actualizado": "fecha ISO en UTC",
  "eventos": [
    {
      "tipo": "evento | exposicion",
      "titulo": "texto",
      "desde": "AAAA-MM-DD",
      "hasta": "AAAA-MM-DD",
      "hora": "HH:MM (opcional)",
      "lugar": "texto",
      "lugarId": "id del catálogo de lugares de la app (opcional)",
      "precio": "texto (opcional)",
      "completo": true,
      "fuente": "https://… (web oficial)"
    }
  ]
}
```

Dominios admitidos: aytobadajoz.es, teatrolopezdeayala.es, feriabadajoz.es, dip-badajoz.es,
muba.badajoz.es, meiac.es, museoarqueologicobadajoz.juntaex.es,
redbibliotecasmunicipalesbadajoz.es y bibliotecaspublicas.es/badajoz.

---

# Lecturas «Mientras viajas» (`lecturas.json`)

Lista de lecturas en rotación de la pantalla «Mientras viajas».

- Una tarea programada de Claude la renueva cada semana: entran lecturas nuevas y salen las que llevan más tiempo (entre 11 y 14 en total).
- Solo textos **resumidos por Bus Badajoz a partir de la Agencia SINC** (CC BY 4.0), sin imágenes, con institución, fecha y enlace al original en `agenciasinc.es`.
- La app lo vuelve a comprobar (enlaces https de agenciasinc.es, al menos 3 lecturas válidas). Si falla, enseña la última lista guardada o las lecturas internas de la app.

```json
{
  "actualizado": "fecha ISO en UTC",
  "lecturas": [
    {
      "id": "texto-corto-unico",
      "titulo": "texto",
      "texto": "resumen de 400-600 caracteres",
      "articuloOriginal": "título del artículo de SINC",
      "fuente": {
        "institucion": "texto (puede ir vacío)",
        "fecha": "DD/MM/AAAA",
        "url": "https://www.agenciasinc.es/…",
        "detalle": "revista (opcional)",
        "url2": "https://www.agenciasinc.es/… (opcional)"
      },
      "nota": "texto (opcional)",
      "alta": "AAAA-MM-DD (día en que entra; la app la marca «Nueva» 7 días)"
    }
  ]
}
```
