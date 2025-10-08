# Streamlit Hash Demo — SHA256/SHA1/SHA512/BLAKE2 + Salt/Pepper + HMAC (100% Web)

App didáctica para calcular y comprender funciones hash desde el navegador:
- Hash de textos y archivos (por defecto SHA-256).
- Comparador de hashes.
- Salting (sal aleatoria) y peppering (pepper en `st.secrets`).
- HMAC (clave en `st.secrets`).
- Hash incremental con barra de progreso (chunk configurable).
- Descarga de resultados (CSV).

> **Importante**: Hash ≠ cifrado. Hash asegura integridad; HMAC aporta autenticación del mensaje con clave.
