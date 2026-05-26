# PROGRAMA-PHYTON
"""Sistema de clasificacion de compromiso de clientes.

Este script evalua la duracion de la sesion y la cantidad de clics
para determinar si el compromiso de cada cliente es ALTO, MEDIO o BAJO.
"""

def crear_matriz_clientes() -> list[list[object]]:
    """Devuelve la matriz con los datos de los clientes."""
    return [
        ["C001", 250, 10],
        ["C002", 40, 2],
        ["C003", 120, 5],
        ["C004", 300, 12],
        ["C005", 50, 7],
    ]


HIGH_ENGAGEMENT_DURATION = 180
HIGH_ENGAGEMENT_CLICS = 8
LOW_ENGAGEMENT_DURATION = 60
LOW_ENGAGEMENT_CLICS = 3


def clasificar_compromiso(duracion: int, clics: int) -> str:
    """Determina el nivel de compromiso segun duracion y clics."""
    if duracion > HIGH_ENGAGEMENT_DURATION and clics > HIGH_ENGAGEMENT_CLICS:
        return "ALTO"

    if duracion < LOW_ENGAGEMENT_DURATION or clics < LOW_ENGAGEMENT_CLICS:
        return "BAJO"

    return "MEDIO"


def mostrar_encabezado() -> None:
    print("=" * 52)
    print("   SISTEMA DE CLASIFICACION DE COMPROMISO")
    print("=" * 52)
    print("        DESARROLLADO EN PYTHON")
    print("=" * 52)
    print()


def mostrar_resultado(id_cliente: str, duracion: int, clics: int, nivel_compromiso: str) -> None:
    print(f"ID CLIENTE: {id_cliente}")
    print(f"DURACIÓN DE SESIÓN: {duracion} segundos")
    print(f"CANTIDAD DE CLICS: {clics}")
    print(f"NIVEL DE COMPROMISO: {nivel_compromiso}")
    print("-" * 52)


def mostrar_pie() -> None:
    print()
    print("=" * 52)
    print("   PROCESO FINALIZADO CORRECTAMENTE")
    print("=" * 52)


def main() -> None:
    mostrar_encabezado()

    for id_cliente, duracion, clics in crear_matriz_clientes():
        nivel_compromiso = clasificar_compromiso(duracion, clics)
        mostrar_resultado(id_cliente, duracion, clics, nivel_compromiso)

    mostrar_pie()


if __name__ == "__main__":
    main()
