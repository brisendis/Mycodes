# Mycodes
"""
╔══════════════════════════════════════════════════════════════════╗
║         SPOTIFY — Borrar Me Gustas por Fecha                    ║
║  Elimina canciones que diste "me gusta" antes de una fecha dada ║
╚══════════════════════════════════════════════════════════════════╝

REQUISITOS:
    pip install spotipy requests

CONFIGURACIÓN PREVIA (solo una vez):
    1. Ve a https://developer.spotify.com/dashboard
    2. Crea una app → anota Client ID y Client Secret
    3. En "Edit Settings" de tu app, agrega este Redirect URI:
           http://127.0.0.1:8888/callback
    4. Pon tus credenciales directamente en las constantes de abajo.
"""

import os
import sys
import time
import requests
from datetime import datetime, timezone

import spotipy
from spotipy.oauth2 import SpotifyOAuth

# ─────────────────────────────────────────────
#  CONFIGURACIÓN — edita esto con tus datos
# ─────────────────────────────────────────────
CLIENT_ID     = os.getenv("SPOTIPY_CLIENT_ID",     "CLIENT_ID")
CLIENT_SECRET = os.getenv("SPOTIPY_CLIENT_SECRET", "SECRET_CLIENT")
REDIRECT_URI  = os.getenv("SPOTIPY_REDIRECT_URI",  "TU_URI")

# Fecha límite: se borrarán canciones con "me gusta" ANTERIORES a esta fecha
FECHA_LIMITE = datetime(2024, 1, 1, tzinfo=timezone.utc)

# Modo simulación: si es True, NO borra nada (solo muestra qué borraría)
MODO_SIMULACION = False

# Pausa entre lotes para no saturar la API (segundos)
PAUSA_ENTRE_LOTES = 0.3
# ─────────────────────────────────────────────


SCOPE             = "user-library-read user-library-modify"
LIMITE_POR_PAGINA = 50   # máximo permitido por la API
LIMITE_BORRADO    = 20   # lotes pequeños para evitar errores


def conectar() -> spotipy.Spotify:
    """Autenticación OAuth con Spotify."""
    auth = SpotifyOAuth(
        client_id=CLIENT_ID,
        client_secret=CLIENT_SECRET,
        redirect_uri=REDIRECT_URI,
        scope=SCOPE,
        open_browser=True,
    )
    sp = spotipy.Spotify(auth_manager=auth)
    usuario = sp.current_user()
    print(f"\n✅  Conectado como: {usuario['display_name']} ({usuario['id']})")
    return sp


def obtener_canciones_a_borrar(sp: spotipy.Spotify) -> list[dict]:
    """
    Recorre todos los 'me gustas' y devuelve los que son anteriores
    a FECHA_LIMITE con su id y metadatos para el log.
    """
    print(f"\n🔍  Buscando canciones con 'me gusta' antes de {FECHA_LIMITE.date()}…\n")

    a_borrar: list[dict] = []
    offset = 0
    total  = None
    pagina = 1

    while True:
        resultado = sp.current_user_saved_tracks(limit=LIMITE_POR_PAGINA, offset=offset)

        if total is None:
            total = resultado["total"]
            print(f"     Total de 'me gustas' en tu biblioteca: {total}")

        items = resultado.get("items", [])
        if not items:
            break

        for item in items:
            if not item or not item.get("track"):
                continue

            added_at_str = item.get("added_at", "")
            track        = item["track"]
            track_id     = track.get("id")

            if not track_id or not added_at_str:
                continue

            # La fecha llega en formato ISO 8601, p. ej. "2023-11-04T18:32:15Z"
            added_at = datetime.fromisoformat(added_at_str.replace("Z", "+00:00"))

            if added_at < FECHA_LIMITE:
                artistas = ", ".join(a["name"] for a in track.get("artists", []))
                a_borrar.append({
                    "id":       track_id,
                    "nombre":   track.get("name", "Desconocido"),
                    "artistas": artistas,
                    "added_at": added_at_str,
                })

        progreso = min(offset + LIMITE_POR_PAGINA, total)
        print(f"     Página {pagina:>3} | Revisadas: {progreso}/{total} | "
              f"Para borrar hasta ahora: {len(a_borrar)}", end="\r")

        if not resultado.get("next"):
            break

        offset += LIMITE_POR_PAGINA
        pagina += 1
        time.sleep(PAUSA_ENTRE_LOTES)

    print()  # salto de línea tras el \r
    return a_borrar


def mostrar_resumen(canciones: list[dict]) -> None:
    """Imprime una muestra de las canciones que se van a borrar."""
    if not canciones:
        print("\n✨  No hay canciones que borrar (todas son de 2024 en adelante).")
        return

    print(f"\n{'─'*60}")
    print(f"  Canciones a eliminar: {len(canciones)}")
    print(f"{'─'*60}")

    muestra = canciones[:10]
    if len(canciones) > 20:
        muestra = canciones[:5] + [None] + canciones[-5:]

    for item in muestra:
        if item is None:
            print("     … (más canciones) …")
        else:
            fecha = item["added_at"][:10]
            print(f"  [{fecha}]  {item['artistas']} — {item['nombre']}")

    print(f"{'─'*60}")


def borrar_en_lotes(sp: spotipy.Spotify, canciones: list[dict]) -> None:
    """
    Elimina los 'me gustas' usando el nuevo endpoint DELETE /me/library
    con URIs de Spotify (cambio de API de febrero 2026).
    """
    total    = len(canciones)
    borradas = 0

    for i in range(0, total, LIMITE_BORRADO):
        lote = canciones[i : i + LIMITE_BORRADO]

        if MODO_SIMULACION:
            print(f"  [SIMULACIÓN] Lote {i//LIMITE_BORRADO + 1}: "
                  f"se borrarían {len(lote)} canciones.")
        else:
            # Nuevo endpoint: /me/library con URIs como query param
            uris = [f"spotify:track:{c['id']}" for c in lote]

            token = sp.auth_manager.get_access_token(as_dict=False)
            respuesta = requests.delete(
                "https://api.spotify.com/v1/me/library",
                headers={
                    "Authorization": f"Bearer {token}",
                    "Content-Type":  "application/json",
                },
                params={"uris": ",".join(uris)},
            )

            if respuesta.status_code not in (200, 204):
                print(f"\n❌  Error en lote {i//LIMITE_BORRADO + 1}: "
                      f"{respuesta.status_code} — {respuesta.text}")
                print("    Abortando para no perder progreso.")
                break

            borradas += len(lote)
            print(f"  🗑️  Borradas {borradas}/{total}…", end="\r")
            time.sleep(PAUSA_ENTRE_LOTES)

    if not MODO_SIMULACION:
        print(f"\n\n✅  ¡Listo! Se eliminaron {borradas} 'me gustas' de tu biblioteca.")


def confirmar(n: int) -> bool:
    """Pide confirmación al usuario antes de borrar."""
    print(f"\n⚠️   Esto eliminará {n} 'me gustas' de manera permanente.")
    print("     Escribe  SI  para confirmar, cualquier otra cosa para cancelar.")
    respuesta = input("     → ").strip().upper()
    return respuesta == "SI"


def main() -> None:
    # Validaciones rápidas
    if CLIENT_ID == "TU_CLIENT_ID_AQUI" or CLIENT_SECRET == "TU_CLIENT_SECRET_AQUI":
        print("\n❌  Debes configurar CLIENT_ID y CLIENT_SECRET antes de ejecutar.")
        print("    Edita las constantes al inicio del archivo.")
        sys.exit(1)

    if MODO_SIMULACION:
        print("\n" + "="*60)
        print("   MODO SIMULACIÓN ACTIVADO — no se borrará nada")
        print("   Cambia MODO_SIMULACION = False para borrar de verdad")
        print("="*60)

    sp = conectar()

    canciones = obtener_canciones_a_borrar(sp)
    mostrar_resumen(canciones)

    if not canciones:
        return

    if MODO_SIMULACION:
        print(f"\n💡  En modo real se borrarían {len(canciones)} canciones.")
        print("   Pon MODO_SIMULACION = False y vuelve a ejecutar.\n")
        return

    if confirmar(len(canciones)):
        borrar_en_lotes(sp, canciones)
    else:
        print("\n❌  Operación cancelada. No se borró nada.")


if __name__ == "__main__":
    main()
