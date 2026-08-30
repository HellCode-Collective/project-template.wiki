# CLI banner gallery / Galería de banners CLI

[English](#english) · [Español](#español)

## English

Every interactive HC² CLI earns a memorable entrance. Automation earns silence.
The repository's `docs/CLI_STYLE.md` is the normative standard; this page is a
small gallery for inspiration.

### Compact

```text
[ HC² // ember ]  BUILD · BREAK · HARDEN
```

### Framed

```text
+--[ HC² / SIGNAL-FORGE ]----------------------------+
| BUILD :: make the intent visible                   |
| BREAK :: test the dangerous assumption             |
| HARDEN :: keep the evidence                        |
+-----------------------------------------------------+
```

### The non-negotiable part

- Render the banner only for an interactive human by default.
- Keep `--quiet`, `--no-banner`, pipes, and structured output clean.
- Respect `NO_COLOR` and provide a readable plain-text form.
- Keep the tool name and version available without the artwork.

Share your banner in **Show and tell**. Style can be wild; behavior must be
predictable.

## Español

Cada CLI interactiva de HC² se gana una entrada memorable. La automatización se
gana el silencio. `docs/CLI_STYLE.md` contiene el estándar normativo del
repositorio; esta página es una pequeña galería de inspiración.

### Compacto

```text
[ HC² // ember ]  BUILD · BREAK · HARDEN
```

### Enmarcado

```text
+--[ HC² / SIGNAL-FORGE ]----------------------------+
| BUILD :: haz visible la intención                  |
| BREAK :: prueba la suposición peligrosa            |
| HARDEN :: conserva las evidencias                   |
+-----------------------------------------------------+
```

### La parte no negociable

- Muestra el banner por defecto solo ante una persona en modo interactivo.
- Mantén limpios `--quiet`, `--no-banner`, las tuberías y la salida estructurada.
- Respeta `NO_COLOR` y ofrece una variante de texto plano legible.
- Mantén disponibles el nombre y la versión sin depender del dibujo.

Comparte tu banner en **Show and tell**. El estilo puede ser salvaje; el
comportamiento debe ser predecible.
