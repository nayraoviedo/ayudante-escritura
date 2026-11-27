# Ayudante de escritura

Un ayudante para escritores que corrige ortografía, mejora la conexión entre ideas, da opiniones de editor y propone ideas para novelas y textos cortos, **respetando la voz y la esencia del autor**.

Funciona con herramientas gratuitas:
- Una IA gratuita a elección para corregir, pulir, conectar ideas y dar sugerencias:
  - **Google Gemini**: clave en https://aistudio.google.com/apikey
  - **Groq**: clave en https://console.groq.com/keys
  - **OpenRouter** (solo modelos `:free`): clave en https://openrouter.ai/keys
- **LanguageTool** (API pública gratuita) para la ortografía, sin necesidad de clave.

## Cómo usarlo

1. Abre `index.html` en tu navegador (Chrome, Edge o Firefox) o entra a la versión publicada en GitHub Pages.
2. Pulsa **Configurar IA**, elige el proveedor y pega tu clave gratuita. Puedes guardar una clave por proveedor y cambiar cuando alguna llegue a su límite.
3. Escribe o pega tu texto y elige una acción.

## Funciones

- **Ortografía**: subraya los errores y propone correcciones (funciona sin IA).
- **Corregir y pulir**: ortografía, gramática y estilo, con cada cambio explicado.
- **Conectar ideas**: transiciones, orden y fluidez.
- **Opinión del editor**: fortalezas, debilidades, ritmo y voz.
- **Ideas para la historia**: tramas, personajes, giros y escenas.
- **¿Cómo sigue?**: tres caminos posibles para continuar.
- **Preguntar**: cualquier pregunta sobre tu texto.

### Mis textos e historial
- Guarda todos tus escritos en el navegador; ábrelos, crea nuevos o elimínalos desde **Mis textos**.
- Cada texto tiene **versiones**: se guardan solas antes de aplicar cambios de la IA, cada 10 minutos de escritura y cuando pulsas **Guardar versión**. Puedes compararlas con el texto actual o restaurarlas.
- **Copia de seguridad**: descarga todos tus textos en un archivo `.json` e impórtalos en otro dispositivo.

Nada cambia hasta que pulses **Aplicar**, puedes ver los cambios marcados y siempre puedes **Deshacer**. Si seleccionas un fragmento, el ayudante trabaja solo sobre él.

## Privacidad

Las claves y el borrador se guardan solo en tu navegador (localStorage). El texto se envía al proveedor de IA elegido o a LanguageTool únicamente cuando pulsas una acción.
