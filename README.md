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
