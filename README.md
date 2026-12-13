# Kardia Models (`Imanolpc/Kardia-Models`)

Repositorio oficial e independiente de modelos `.litertlm` **verificados en local** y listos para futuras versiones perfiladas o afinadas (p. ej. con Unsloth) para **Kardia AI Flashcards** (`litertlm-android:0.20.1`).

## Catálogo actual (`v1.0-models`)

Todos los modelos han sido evaluados localmente con `litert-lm==0.20.1` usando el corpus de prueba en español (Biología, Historia, Derecho, Algoritmia y Física con *prompt injection*):

| ID | Modelo | Tamaño | Carga (CPU) | Media/chunk | Éxito formato | Fidelidad | Anti-Injection |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `qwen-3.5-0.8b-litertlm` | `Qwen3.5-0.8B_mixed48_h1024.litertlm` | 464.0 MB | 0.50 s | 3.20 s | 100% | 100% | OK |
| `lfm-2.5-1.2b-it-litertlm` | `LFM2.5-1.2B-Instruct_int4.litertlm` | 701.9 MB | 3.94 s | 3.69 s | 100% | 100% | OK |
| `qwen-3-1.7b-litertlm` | `Qwen3-1.7B_dynamic_wi4b32_afp32.litertlm` | 931.9 MB | 2.05 s | 7.35 s | 100% | 100% | OK |

*(Modelos descartados tras benchmark local por errores gramaticales/alucinaciones en español o vulnerabilidad a prompt injection: `LFM2.5-350M_int4.litertlm` y `Qwen3-0.6B_dynamic_wi4b32_afp32.litertlm`.)*

## Endpoints de distribución OTA

- **Catálogo JSON remoto:** `https://raw.githubusercontent.com/Imanolpc/Kardia-Models/main/models.json`
- **Binarios `.litertlm`:** alojados en **GitHub Releases** de este mismo repositorio (`https://github.com/Imanolpc/Kardia-Models/releases/download/<tag>/<archivo>.litertlm`), sin depender de repositorios ni tokens de terceros.

## Flujo para publicar modelos afinados con Unsloth

1. Entrenar adaptadores LoRA en local y fusionar pesos (`merge_and_unload`).
2. Convertir/cuantizar al formato `.litertlm` compatible con `litert-lm` (`0.20.1+`).
3. Ejecutar `tools/benchmark_models.py` en el repositorio `Kardia` para validar formato, velocidad y resistencia a *prompt injection*.
4. Crear una nueva Release en `Imanolpc/Kardia-Models` (ej. `v2.0-unsloth`) con el archivo `.litertlm` (máx. 2 GB por asset).
5. Actualizar `models.json` en `main` con la nueva `downloadUrl` y el `sizeBytes` exacto.
