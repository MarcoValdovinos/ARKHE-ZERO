# ARKHE-ZERO • PCS-51-49

**Protocolo local-first para sellar y verificar autoría humano-IA.**

> 51% Humano / 49% IA — Verificable con SHA-256, JSON canónico RFC 8785 y firmas híbridas Ed25519 + ML-DSA-65 (NIST FIPS 204).

[![PCS-51-49](https://img.shields.io/badge/PCS--51--49-51%25%20Humano%20%2F%2049%25%20IA-blue)](https://github.com/SYCRO-VALDOVINOS/ARKHE-ZERO)
[![Verificador](https://img.shields.io/badge/Verificador-PASS-green)](https://github.com/SYCRO-VALDOVINOS/ARKHE-ZERO)
[![Spec](https://img.shields.io/badge/Spec-CC--BY--4.0-lightgrey)](https://github.com/SYCRO-VALDOVINOS/ARKHE-ZERO)
[![Código](https://img.shields.io/badge/Código-Apache--2.0-green)](https://github.com/SYCRO-VALDOVINOS/ARKHE-ZERO)

---

## El problema

Hoy cualquiera puede decir "esto lo hice yo" o "esto lo hizo la IA".
No hay forma de probar quién hizo qué, ni de verificarlo sin confiar en un servidor.

## La solución

ARKHE-ZERO sella cada artefacto en tu máquina, sin subir nada a la nube.

**PCS-51-49** = Protocolo de Custodia y Sello. El humano mantiene el 51% de la autoría, la IA el 49%. Y eso queda sellado y verificable por cualquiera.

## Qué garantiza / Qué NO garantiza

| ✅ SÍ garantiza | ❌ NO garantiza |
| :--- | :--- |
| Integridad de bytes (SHA-256) | Fecha cierta legal |
| Firma híbrida Ed25519 + ML-DSA-65 | Identidad civil |
| Trazabilidad 51/49 | Autoría legal ante tribunal |
| Verificación offline, sin servidor | |

> **Honestidad técnica:** Para fecha cierta legal necesitas PSC NOM-151 / QTSA eIDAS vía RFC 3161. Para identidad civil necesitas e.firma / certificado cualificado. ARKHE-ZERO está listo para conectarse a eso, pero no finge serlo.

## Quickstart — 30 segundos

```bash
git clone https://github.com/SYCRO-VALDOVINOS/ARKHE-ZERO.git
cd ARKHE-ZERO
npm install
node scripts/generate-and-verify-vectors.mjs --verify-only
node scripts/verify-vc.mjs && node scripts/verify-audit-report.mjs