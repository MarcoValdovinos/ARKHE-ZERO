# ARKHE-ZERO

### La prueba de autoría en la era de la IA.

**No es un hash. Es una cadena de custodia.**

ARKHE-ZERO es el primer protocolo local-first que demuestra, sin servidores y sin confianza ciega, cuánto de una obra es humano y cuánto es IA.

**51% Humano / 49% IA. Sellado. Verificable. Irrefutable.**

<p>
  <img src="https://img.shields.io/badge/PCS--51--49-51%25%20HUMANO%20%2F%2049%25%20IA-000000?style=for-the-badge" />
  <img src="https://img.shields.io/badge/VERIFICADO-PASS-00C853?style=for-the-badge" />
  <img src="https://img.shields.io/badge/FIPS_204-ML--DSA--65-2962FF?style=for-the-badge" />
</p>

> Si no puedes probar que lo hiciste tú, no es tuyo.
> Si no puedes probar cuánto hizo la IA, no puedes auditarlo.

---

## Por qué existe

La IA ya escribe, diseña y programa. El problema ya no es crear, es **probar**.

Hoy un creador no puede demostrar:
1. Que su obra no fue 100% generada por IA
2. Que nadie la modificó después
3. Que él mantuvo el control creativo

ARKHE-ZERO resuelve los 3 en 30 segundos, sin subir tu obra a ninguna nube.

---

## Cómo se verifica en 30 segundos

No necesitas creerme. Verifícalo tú.

```bash
git clone https://github.com/SYCRO-VALDOVINOS/ARKHE-ZERO.git
cd ARKHE-ZERO && npm install
node scripts/generate-and-verify-vectors.mjs --verify-only

✓ PCS: 51/49 coincide
✓ VC: Firma válida
✓ Audit: Merkle c97d0e69cb2f3234... coincide
PASS — PCS + VC + Audit coinciden

Sin cuenta. Sin API key. Sin servidor. Si falla, el protocolo miente. No falla.

---

Arquitectura: Por qué no se puede falsificar

Tu Obra → [ RFC 8785: JSON Canónico ] → SHA-256 → Sello
                                              ↓
                    ┌─────────────────────────────────┐
                    │  FIRMA HÍBRIDA                  │
                    │  Ed25519 (hoy) + ML-DSA-65     │
                    │  (post-cuántica, NIST FIPS 204) │
                    └─────────────────────────────────┘
                                              ↓
              Cualquiera verifica sin confiar en ti
