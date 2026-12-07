# solucion-problema1-reto-5pyton
Clasificación de sesiones de clientes basada en duración y clics

# Funcion que clasifica el compromiso de un cliente
def clasificar_compromiso(duracion, clics):
    # Si se quedo mas de 180 segundos y dio mas de 8 clics, es Alto
    if duracion > 180 and clics > 8:
        return "Alto"
    # Si se quedo menos de 60 segundos o dio menos de 3 clics, es Bajo
    elif duracion < 60 or clics < 3:
        return "Bajo"
    # En cualquier otro caso, es Medio
    else:
        return "Medio"

# Funcion de informe final
def mostrar_informe(sesiones):
    print("=" * 60)
    print(f"{'ID Cliente':<10} | {'Duracion (s)':<15} | {'Clics':<5} | {'Clasificacion'}")
    print("=" * 60)
    
 # Recorremos la matriz (lista de listas) para revisar cada cliente
for sesion in sesiones:
id_cliente = sesion[0]
 duracion = sesion[1]
clics = sesion[2]
        
# Llamamos a la funcion para saber la clasificacion
nivel = clasificar_compromiso(duracion, clics)
        
# Imprimimos el resultado en pantalla
print(f"{id_cliente:<10} | {duracion:<15} | {clics:<5} | {nivel}")
    
print("=" * 60)
    
# Datos iniciales: Creamos la matriz con al menos 5 sesiones
# Formato: [ID del Cliente, Duracion en segundos, Numero de clics]
matriz_sesiones = [
    ["C001", 200, 10],  # Deberia ser "Alto"
    ["C002", 50, 2],    # Deberia ser "Bajo"
    ["C003", 120, 5],   # Deberia ser "Medio"
    ["C004", 300, 12],  # Deberia ser "Alto"
    ["C005", 45, 4],    # Deberia ser "Bajo" (porque duracion < 60)
    ["C006", 150, 2]    # Deberia ser "Bajo" (porque clics < 3)
]

# Ejecutamos el programa
if __name__ == "__main__":
    print("--- Informe de Nivel de Compromiso de Sesiones ---\n")
    mostrar_informe(matriz_sesiones)
    print("\n--- Fin del Informe ---")
